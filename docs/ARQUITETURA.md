# Arquitetura da plataforma davbr

> A referência curta: os tipos de unidade, a árvore, as regras de dependência e de camada, quem as
> fiscaliza e como criar uma unidade nova. A explicação longa, com o porquê de cada regra, um tour
> pelas unidades, uma rodada do job atravessando o código e os casos de contribuição, está na
> [aula de arquitetura](onboarding/arquitetura-monorepo.md). As decisões que sustentam isto são as
> ADRs 008 a 018, em [kb/decisoes/](kb/decisoes/README.md).
>
> Versão, build, release e deploy: [versionamento-e-deploy.md](versionamento-e-deploy.md).

---

## 1. A árvore

```text
Br-automation/
├── apps/<produto>/<app>/      o que SOBE sozinho: job, API, CLI, site (composition root)
├── products/<produto>/        o que é de UM produto: as regras e o vocabulário dele
├── libs/
│   ├── platform/              infraestrutura de todo app: configuração, log, http, tempo
│   ├── integrations/          cliente de UM sistema externo: arcgis, fabric, notifications
│   ├── capabilities/          mecanismo técnico sem dono de negócio: pdf, excel/csv, templating
│   ├── domains/               regra de negócio genérica com estado: execução, checkpoint, artefato
│   └── web/                   pacotes TypeScript: o design system ERM
├── tooling/                   a CLI `dev`, os modelos do `dev new` e o schema do manifesto
├── deploy/fabric/             como um app chega ao Fabric: BOM, instalador, publicação
├── tests/                     testes do repositório inteiro: arquitetura, paridade, deploy
├── scripts/                   utilitários que não são unidade (templates em branco, GitHub)
├── docs/                      ADRs, KB da plataforma, planejamento, a aula, o legado
└── .releases/                 o BOM de cada release de app
```

Hoje há 13 unidades: o app `field-sync-job`, o produto `field-automation` e onze libs (dez Python
e uma TypeScript). A lista viva é o `unit.yaml` de cada uma; `uv run dev version` mostra todas.

## 2. A unidade e o manifesto

Toda pasta que é unidade tem um `unit.yaml` ao lado do código ([ADR 012](kb/decisoes/012-manifesto-unit-yaml.md)):

| Campo | O que diz |
|---|---|
| `id` | o nome da unidade (`field-automation`, `arcgis`) |
| `kind` | o tipo: `platform`, `integration`, `capability`, `domain`, `product`, `app`, `web` |
| `product` | a que produto pertence (só para `product` e `app`) |
| `language` | `python` ou `typescript` |
| `lifecycle` | `production`, `pilot`, `prototype` ou `deprecated`; app `production` não depende de `prototype` |
| `owners` | quem revisa |
| `depends_on` | as unidades que ela pode importar, e só essas |
| `pure_modules` | os módulos de uma integração sem I/O, que a `application/` de quem a usa pode importar |
| `stages` | as etapas do produto, de cima para baixo (ver a seção 5) |
| `runtime` | onde o app roda: `fabric-job`, `fastapi-api`, `azure-function`, `react-web`, `cli` |
| `data.tables_owned` | as tabelas que a unidade grava, para quem grava dado |

O `.importlinter` e o `.github/CODEOWNERS` são **gerados** do manifesto (`uv run dev gen`); nunca se
editam à mão.

## 3. Os tipos e a regra entre eles (D1)

O `tooling` valida o `depends_on` de cada unidade contra esta tabela
(`ALLOWED_DEPENDENCY_KINDS`, em `tooling/src/davbr_tooling/manifest.py`):

| A unidade é… | …pode depender de |
|---|---|
| `platform` | `platform` |
| `integration` | `platform` |
| `capability` | `platform`, `capability` |
| `domain` | `platform`, `capability`, `integration` (esta, só pela camada `adapters/`) |
| `product` | `platform`, `capability`, `integration`, `domain` |
| `app` | tudo, menos outro app |
| `web` (TypeScript) | `web` |

E o que nunca acontece: produto não importa produto; integração e capability não importam domain;
a camada `domain/` de qualquer unidade não importa integração nenhuma; ciclo de dependência.

**Onde vai um código novo?** Ele vai para `libs/` quando responde "sim" às quatro perguntas da
[ADR 008](kb/decisoes/008-estrutura-apps-products-libs.md):

1. a API não carrega vocabulário de produto;
2. outro tipo de produto da fila usaria;
3. dá para testar sozinho;
4. tem dono.

Na dúvida, escolha a lib quando mover depois sairia caro. Entre os tipos de lib:

- **integration** fala com UM sistema externo e não sabe o que é regra de negócio;
- **capability** é mecanismo técnico reutilizável (gerar PDF, exportar Excel) sem estado de negócio;
- **domain** é regra de negócio genérica com estado (lease, checkpoint, rastreio de arquivo);
- **platform** é o que todo app usa (ler ambiente, log, http, relógio). Cuidado com o "é genérico,
  vai para a platform": é assim que nascia o antigo `davbrcore`.

## 4. Dentro de uma unidade: Ports & Adapters

`domain` e `product` têm camadas, de cima para baixo:

```text
adapters/      fala com o mundo: Spark, delta-rs, SQLite, disco, ArcGIS, e-mail
application/   os casos de uso: orquestram portas, não sabem de onde o dado vem
ports/         os contratos (Protocol/ABC) que a application usa
domain/        a regra pura: sem relógio, sem I/O, sem integração
```

- Uma camada só importa as de baixo (contrato `camadas` no `.importlinter`).
- O relógio e o I/O chegam por parâmetro: o `domain/` recebe `now`, nunca chama `datetime.now`.
- Integração com I/O só entra pela camada `adapters/`; a `application/` e os `ports/` podem usar
  só os `pure_modules` dela (os modelos e atributos do ArcGIS, o contrato de e-mail).
- A porta é de quem a usa. Exceção única: o `davbr_notifications` publica o `EmailSenderPort` como
  contrato do canal ([ADR 018](kb/decisoes/018-excecao-porta-publicada-pelo-canal.md)).

## 5. As etapas do produto

O produto `field-automation` divide a `application/` em etapas, e uma etapa não importa a de cima
(contrato `etapas`):

```text
maintenance      a manutenção de surveys (painel e vigia): usa o reprocessamento e lê checkpoint
sync_changes     buscar as mudanças no ArcGIS (timer, webhook, ETL)
build_outputs    montar as saídas: documento, e-mail, reprocessamento
commit_outputs   devolver ao mundo: CSV de volta, lookup
```

## 6. O app (composition root)

O app é o único lugar que lê o ambiente, escolhe os adapters (Spark ou delta-rs, Fabric ou local) e
monta tudo. Em `field_sync_job`, `settings.py` é o único que lê variável de ambiente, e `wiring/`
tem uma fábrica por assunto (motor, OneLake, ArcGIS, persistência, logs, artefatos, documentos,
e-mail, manutenção); `providers.py` é a porta de entrada. O app não é linted pelas regras de
camada: ele existe para importar tudo.

Os notebooks do Fabric são cascas: instalam os wheels pelo BOM, apontam o ambiente e chamam o app.
Nenhuma regra mora em célula; testes de arquitetura travam isso.

## 7. Quem fiscaliza

| Regra | Ferramenta | Onde roda |
|---|---|---|
| tipo e `depends_on` (D1), ciclo, versão | `tooling` (`dev check`) | hook de pre-push e CI |
| importação entre unidades, camadas e etapas | `.importlinter` gerado (`dev lint-imports`) | hook e CI |
| tipos | mypy (`dev check`) | hook e CI |
| arquivos gerados em dia | `dev check` | hook e CI |
| notebook só chama o app, sem segredo literal | `tests/architecture/` | pytest |
| o job continua igual | `tests/paridade/` (`pytest -m paridade`) | CI |

O hook e o CI rodam o mesmo `dev check`, de propósito
([nota](kb/hook-e-ci-precisam-checar-a-mesma-coisa.md)).

## 8. Criar uma unidade nova

```bash
uv run dev new <kind> <id> --depends-on <ids> --dry-run   # mostra os arquivos
uv run dev new <kind> <id> --depends-on <ids>             # cria
uv run dev new app <produto>/<app> --runtime fabric-job    # app: fabric-job, fastapi-api ou react-web
uv run dev gen                                            # regenera .importlinter e CODEOWNERS
uv run dev check
```

Os modelos estão em `tooling/templates/` (`python-lib`, `fabric-job`, `fastapi-api`, `react-web`).
A unidade nasce com o nome final `davbr_<nome>` ([ADR 015](kb/decisoes/015-nomes-finais-na-onda.md)),
`lifecycle: prototype` ou `pilot`, testes e README. Detalhe dos casos (mudar o campo, produto novo,
promover para `libs/`, tabela nova, integração nova) na seção 10 da
[aula](onboarding/arquitetura-monorepo.md).

## 9. Para onde isto pode ir

Hoje a plataforma é um monolito modular: unidades isoladas por fronteira de código, rodando no
mesmo runtime, sem rede entre elas. Microsserviço é uma opção de extração, exercida caso a caso
quando houver motivo concreto (escala, time dono, cadência de deploy, tecnologia), e não uma meta
([ADR 003](kb/decisoes/003-microservico-e-opcao-nao-meta.md)). As portas já separam quem chama de
quem implementa, e o app já isola "montar" de "a lógica"; o que faltaria para extrair um serviço
(fronteira de dado no Lakehouse, contrato de rede no lugar da porta em memória) está na seção 12 da
[aula](onboarding/arquitetura-monorepo.md).

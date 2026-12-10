# Versionamento, release e deploy

> Como cada unidade é versionada de forma independente, como um app vira release e como o release
> chega ao Fabric, passando por homologação e produção. Leia antes de mexer em versão ou publicar.
>
> As unidades e as regras entre elas: [ARQUITETURA.md](ARQUITETURA.md). Decisões:
> [ADR 002](kb/decisoes/002-versionamento-independente-por-pacote.md) (versão por unidade),
> [ADR 009](kb/decisoes/009-trunk-based-e-release-por-app.md) (trunk-based e release por app),
> [ADR 010](kb/decisoes/010-python-3-13-e-lock-unico.md) (Python 3.13 e um lock só).
> O passo a passo do Fabric: [deploy/fabric/README.md](../deploy/fabric/README.md).

---

## 1. O modelo em uma frase

**Cada unidade tem a própria versão e sobe sozinha; o app só muda de versão no release, depois de
provar que o conjunto inteiro funciona; e o que vai para o Fabric é sempre o conjunto inteiro,
conferido por hash.**

```mermaid
flowchart LR
    E[edito uma lib] --> B["dev bump lib patch<br/>(só ela muda de versão)"]
    B --> R["dev release app patch<br/>(testa o fecho, sobe o app, grava o manifesto)"]
    R --> PR["PR com o bump e o manifesto<br/>(o CI constrói os wheels uma vez e simula a promoção)"]
    PR --> M["main: release.yml promove o artefato do CI<br/>e cria a tag app@versão e o GitHub Release"]
    M --> H[homologação: publicação e smoke manuais]
    H --> P[produção: o mesmo artefato, depois da aprovação]
```

## 2. Versão independente por unidade

Mexer numa unidade sobe só a versão dela. As outras ficam onde estão.

```bash
uv run dev version                          # a versão de cada unidade
uv run dev bump notifications patch         # 0.3.0 -> 0.3.1, só ela
uv run dev bump notifications minor         # 0.3.0 -> 0.4.0
uv run dev bump notifications 1.4.0         # versão explícita
```

Isso não quebra ninguém por duas razões:

1. **Dependência interna sem pino.** Uma unidade depende de `"davbr-notifications"`, nunca de
   `"davbr-notifications==0.3.0"`. No workspace, todo mundo usa a versão que está na árvore.
2. **A dependência só desce** ([ARQUITETURA.md](ARQUITETURA.md), seção 3). Uma integração não é
   importada por outra integração nem por uma capability: o raio de uma mudança é a unidade, quem
   está acima dela e o app.

**Um lock só.** O monorepo tem um workspace `uv` e um `uv.lock`, em Python 3.13. Por isso as
dependências de terceiros são em faixa, nunca pino exato num membro: todos os membros precisam
continuar co-resolvíveis.

```bash
uv sync --group dev --group test            # SEMPRE com os grupos: sem eles o uv desinstala o de teste
```

### O gate que impede o mesmo número com outro conteúdo

O `dev check` (hook e CI) reprova quando o `src/` de uma unidade do fecho de um app mudou desde o
último release daquele app e a versão dela não subiu. O ponto de comparação é o último commit que
gravou `.releases/<app>.json`. A mensagem já traz o comando: `uv run dev bump <unidade> patch`.

Isso existe porque o número, sozinho, não prova o conteúdo. Em 2026-09-01 um pacote ficou com o
mesmo número e outro conteúdo, o Fabric manteve o antigo e a rodada morreu em `ImportError`. Na
primeira rodada do gate, em 2026-11-03, apareceram três casos reais do mesmo tipo.

## 3. O release do app: provar o prato

Trocar o número do app não impede o app de quebrar. O que protege é rodar os testes do app contra
as versões novas das unidades **antes** de servir. Por isso todo deploy passa pelo `release`.

```bash
uv run dev release field-sync-job patch --dry-run    # mostra o fecho e o que mudaria
uv run dev release field-sync-job patch              # faz de verdade
```

O `release` trabalha sobre o **fecho** do app: o app e tudo de que ele depende, calculado pelo
`depends_on` dos `unit.yaml`, com as dependências primeiro. Ninguém lista pacote à mão.

```mermaid
flowchart TD
    S[dev release field-sync-job patch] --> T[1. Testes do fecho e paridade]
    T -->|falhou| X[PARA: conserte antes de servir]
    T -->|passou| L[2. Gate de versão e fronteiras]
    L --> B[3. Sobe a versão do APP: único momento em que ele muda]
    B --> W[4. Ensaio do build do fecho em dist/app/]
    W --> D[5. Grava .releases/app.json: o manifesto, sem hash]
    D --> P[PR com o bump e o manifesto]
```

O **manifesto** (`.releases/<app>.json`, versionado) guarda só as decisões: o app, a versão, a
versão de cada unidade do fecho e os terceiros que o Built-in do Fabric precisa ter
(`deploy/fabric/apps.yaml`, hoje o `reportlab`).

O **BOM** (`dist/<app>/<app>.bom.json`) é gerado pelo build e acrescenta o arquivo e o **sha256** de
cada wheel, na ordem de instalação. Ele vive no artefato do CI e no GitHub Release, **não no git**:
hash de arquivo gerado não é fonte, porque depende da máquina que o gerou. Dois builds seguidos na
mesma plataforma dão o mesmo sha256 (medido em 2026-11-03), mas o wheel feito no Windows não tem o
mesmo sha256 do feito no Linux: o ZIP registra a plataforma de origem (medido em 2026-11-19, 12 de
12 wheels). Por isso o build oficial é um só, o do CI, em Linux, e o build do `dev release` na sua
máquina é só um ensaio.

## 4. Do PR à tag e ao GitHub Release

O build oficial acontece **uma vez**, no job *Build dos wheels* do CI do PR, em Linux. O artefato
fica guardado como `release-candidate-<árvore>`, em que `<árvore>` é o hash da árvore de arquivos que
o CI testou.

Num PR de release (o que muda `.releases/<app>.json`), o mesmo job **simula a promoção**: acha o
artefato pela árvore, baixa, confere e prepara a publicação, parando antes de criar tag e release.
O que daria errado no release de verdade dá errado aqui, no PR.

Quando o PR entra na `main`, o `.github/workflows/release.yml` **não constrói nada**. Ele roda
`scripts/release_promote.py`, o mesmo script da simulação:

1. `plan`: decide quais apps têm manifesto novo e ainda não têm GitHub Release;
2. `locate`: acha o artefato da árvore do commit e confere que veio do CI deste repositório. Se a
   `main` andou depois do CI do PR, a árvore é outra, não há artefato, e o release falha pedindo um
   CI novo, em vez de publicar um pacote que ninguém testou;
3. `verify`: confere cada wheel contra o BOM e o BOM contra o manifesto commitado;
4. `publish`: cria a tag `<app>@<versão>` e o GitHub Release juntos, com os wheels, o
   `requirements.lock`, o BOM e o instalador. Só o GitHub Actions cria essas tags: o ruleset
   `tags-de-release` (`scripts/setup-rulesets.sh`) recusa qualquer outra pessoa.

A tag não é o gatilho, de propósito: tag criada pelo próprio workflow não dispara outro workflow, e
quem cria a tag é ele.

## 5. Homologação e produção (hoje, manuais)

Não há job de homologação nem de produção no GitHub. A infraestrutura (ambientes, service principal
e workspaces) ainda não está pronta, e esses jobs nunca rodaram: ficavam pulados sem a variável
`FABRIC_DEPLOY_ENABLED`. Hoje:

- **Homologação:** publique os arquivos do GitHub Release no Built-in (seção 6) e rode o smoke no
  Fabric. Ele instala pelo BOM e reprova se o Built-in não tiver exatamente os wheels do release.
- **Produção:** o mesmo artefato, depois do smoke de homologação e da aprovação dos donos.
- **O notebook confere o sha256 de cada wheel ao instalar** e para se algum faltar ou divergir. É a
  última proteção, e ela independe do GitHub.

Mesmo artefato nos dois: produção recebe exatamente os wheels que passaram em homologação. Ambiente
é promoção, não rebuild.

## 6. Publicar no Fabric: o conjunto inteiro, em *Resources → Built-in*

Notebook Python do Fabric não tem Environment. Os `.whl` vão na **raiz** de *Resources → Built-in*,
e a instalação vale só para a sessão: roda em toda execução agendada
([nota](kb/notebook-python-do-fabric.md)).

O `dist/<app>/` que o `dev build <app>` gera é exatamente o que vai para o Built-in: os wheels do
fecho, o `<app>.bom.json`, o `bom_install.py` e o `requirements.lock` (só registro).

```bash
python deploy/fabric/publish.py plan --app field-sync-job --builtin <pasta-do-builtin>   # mostra
python deploy/fabric/publish.py sync --app field-sync-job --builtin <pasta-do-builtin>   # aplica
```

O `publish.py`:

- **sobe** todos os wheels do fecho, o BOM e o instalador, inclusive os que não mudaram de número
  (o mesmo número pode ter outro conteúdo);
- **apaga** os outros wheels das nossas unidades (as versões antigas);
- **preserva** o resto: o `reportlab` e qualquer arquivo que não seja wheel nosso.

**O notebook instala pelo BOM** (o setup, o job, o painel, o vigia e o smoke): instala exatamente
os wheels listados, na ordem do fecho, e para se algum faltar ou tiver sha256 diferente. Não há lista
de pacotes fixa no notebook.

**Ponto aberto: o transporte.** O Fabric não documenta API para gravar no Built-in. Até o
`publish.py probe` confirmar um caminho em homologação, a publicação é pelo *Publish Resource
Folder* da extensão do Fabric para VS Code, com a pasta montada pelo `publish.py sync`. O passo a
passo está em [deploy/fabric/README.md](../deploy/fabric/README.md).

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Você
    participant Rel as dev release
    participant CI as CI do PR
    participant GH as release.yml
    participant BI as Fabric · Resources › Built-in
    Dev->>Rel: dev release field-sync-job patch
    Rel->>Rel: testes do fecho + paridade + bump do app + manifesto
    Dev->>CI: abre o PR com o bump e o manifesto
    CI->>CI: constrói os wheels uma vez, guarda o artefato e simula a promoção
    Dev->>GH: merge na main
    GH->>GH: acha o artefato da árvore, confere, cria a tag e o GitHub Release
    Dev->>BI: publish.py sync + Publish Resource Folder (homologação)
    Dev->>BI: smoke: instala pelo BOM e confere o sha256
    Dev->>BI: o mesmo artefato em produção, depois da aprovação
```

## 7. Colinha de comandos

| Quero… | Comando |
|---|---|
| Criar uma unidade nova | `uv run dev new <kind> <id> --depends-on <ids>` ([ARQUITETURA.md](ARQUITETURA.md), seção 8) |
| Ver a versão de cada unidade | `uv run dev version` |
| Subir a versão de **uma** unidade | `uv run dev bump <unidade> <patch\|minor\|major\|X.Y.Z>` |
| Ver o que a branch afeta | `uv run dev affected` |
| Rodar os testes (todos ou só os afetados) | `uv run dev test [--affected]` |
| Gate único (manifesto, versões, fronteiras, mypy) | `uv run dev check` |
| Empacotar o fecho de um app, com BOM | `uv run dev build <app>` (em `dist/<app>/`) |
| Gerar o wheel de uma unidade solta | `uv run dev build <unidade>` |
| Ver o release sem fazer nada | `uv run dev release <app> <parte> --dry-run` |
| Release de um app (com teste) | `uv run dev release <app> <parte>` |
| Ver o que o deploy faria no Built-in | `python deploy/fabric/publish.py plan --app <app> --builtin <pasta>` |

## 8. Erros que este modelo evita

- **Republicar tudo quando mexeu numa unidade** → o `bump` mexe numa só; a versão do app só sobe no
  release.
- **Servir unidade nova sem provar o app** → o `release` roda os testes do fecho e a paridade antes
  de subir o app; falhou, para tudo.
- **Mesmo número, outro conteúdo** → o gate de versão no `dev check`, o BOM com sha256 e o smoke.
- **Pino cascateando** → dependências internas sem `==`; um lock só, em faixa.
- **Wheel esquecido no Fabric** → o fecho vem do manifesto, e o instalador recusa o que não bate com
  o BOM.
- **Pacote publicado diferente do testado** → o build oficial é um só, no CI do PR; o release só
  promove esse artefato, depois de conferir a árvore de arquivos e o sha256 de cada wheel.
- **Credencial do Fabric ao alcance de um job do GitHub** → o workflow de release não usa credencial
  do Fabric; a publicação em produção é manual e depende da aprovação dos donos.

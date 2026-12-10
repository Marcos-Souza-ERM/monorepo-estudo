# Aula de onboarding: a arquitetura do monorepo `Br-automation`

**Para quem é:** quem vai trabalhar no repositório, revisar PR ou explicar a arquitetura para outras
pessoas (time, liderança, cliente interno). Não pressupõe que você conheça o código antigo.

**Estado descrito:** o código depois das ondas 1 a 7 da refatoração (SPEC-RM-10 a RM-60), em
2026-11. O que ainda é plano está marcado como **plano**. Os pacotes antigos `packages/davbr*`
saíram na SPEC-RM-60.

**Como ler:** as seções 1 a 6 são a aula (o porquê e o como). As seções 7 a 9 são o mapa do código
de hoje. As seções 10 e 11 são o manual de contribuição. As seções 12 a 14 são o material para
defender a arquitetura: como escala, os riscos e as perguntas difíceis com resposta.

> A referência curta é o [`docs/ARQUITETURA.md`](../ARQUITETURA.md), reescrito na SPEC-RM-60 a
> partir desta aula. Onde os dois divergirem, vale esta aula e as ADRs 008 a 018.

---

## Sumário

1. [O problema que a arquitetura resolve](#1-o-problema-que-a-arquitetura-resolve)
2. [A arquitetura em uma página](#2-a-arquitetura-em-uma-página)
3. [Os conceitos, um por um](#3-os-conceitos-um-por-um)
4. [A regra entre unidades (D1)](#4-a-regra-entre-unidades-d1)
5. [A regra dentro de uma unidade: camadas e etapas](#5-a-regra-dentro-de-uma-unidade-camadas-e-etapas)
6. [Quem fiscaliza as regras](#6-quem-fiscaliza-as-regras)
7. [Tour pelas unidades de hoje](#7-tour-pelas-unidades-de-hoje)
8. [Uma rodada do job, atravessando o código](#8-uma-rodada-do-job-atravessando-o-código)
9. [Exceções registradas e desvios conscientes](#9-exceções-registradas-e-desvios-conscientes)
10. [Como contribuir sem quebrar a arquitetura](#10-como-contribuir-sem-quebrar-a-arquitetura)
11. [Versão, build, release e deploy](#11-versão-build-release-e-deploy)
12. [Como a arquitetura escala](#12-como-a-arquitetura-escala)
13. [Riscos, custos e o que fazer com eles](#13-riscos-custos-e-o-que-fazer-com-eles)
14. [Perguntas difíceis, com resposta](#14-perguntas-difíceis-com-resposta)
15. [Glossário e onde ler mais](#15-glossário-e-onde-ler-mais)

---

## 1. O problema que a arquitetura resolve

### 1.1 O que existe em produção

Um sistema: o **job de sincronização de campo** (`field-sync-job`). Ele roda agendado num notebook
do Microsoft Fabric e faz isto:

1. equipes de campo preenchem formulários no **Survey123** (ArcGIS);
2. cada resposta vira um registro numa **layer** (tabela do ArcGIS), e perguntas repetidas viram
   **repeats** (tabelas filhas);
3. um **workflow** (JSON) diz qual survey observar e que saídas gerar: PDF, Excel, CSV de volta no
   Survey123, e-mail;
4. a cada rodada o job descobre o que mudou desde a última vez (**checkpoint**), gera as saídas,
   grava no OneLake, registra cada arquivo entregue e só então avança o checkpoint.

### 1.2 O que estava errado com a estrutura antiga

O mesmo comportamento estava espalhado em **9 pacotes** (`davbrcore`, `davbrgis`, `davbrarcgis`,
`davbrfabric`, `davbrpersistence`, `davbrdocuments`, `davbrnotifications`, `davbrautomation_core`,
`davbrautomation_field`) e um app. O problema não era a quantidade, era a **mistura**:

- motor genérico (lease, checkpoint, log) e regra de campo no mesmo pacote;
- `davbrarcgis`, que é vocabulário do ArcGIS, importado por seis pacotes, inclusive o motor de PDF;
- o motor de PDF esperando dados "no formato de survey" (só servia para o campo);
- arquivos de 1800 a 1950 linhas em que duas pessoas não conseguiam trabalhar ao mesmo tempo;
- configuração e dado de cliente versionados no repositório.

### 1.3 O objetivo

Receber **produtos novos** com o mínimo de refatoração. A fila conhecida: um pipeline Fabric de
catálogo ESG, uma API web que gera PDF de avaliação ESG, sites com a identidade ERM e a
`plataforma-automacao` (notificação in-app). Cada um precisa de partes do que o campo já tem
(checkpoint, lease, PDF, e-mail, Fabric), mas **nenhum** precisa do vocabulário de campo.

A pergunta que guia tudo: **"um produto novo consegue usar isto sem levar o campo junto?"**

---

## 2. A arquitetura em uma página

```text
Br-automation/
├── apps/<produto>/<app>/          o que SOBE sozinho: job, API, CLI, site (composition root)
│   └── field-automation/field-sync-job/
├── products/<produto>/            o que é de UM produto: regras e vocabulário dele
│   └── field-automation/
├── libs/
│   ├── platform/                  infraestrutura de todo app: config, log, http, tempo
│   ├── integrations/              cliente de UM sistema externo: arcgis, fabric, notifications
│   ├── capabilities/              mecanismo técnico sem dono de negócio: pdf, excel/csv, templating
│   ├── domains/                   regra de negócio GENÉRICA com estado: execução, checkpoint, artefato
│   └── web/                       pacotes TypeScript: design system ERM
├── tooling/                       a CLI `dev`, os templates do `dev new`, o schema do manifesto
├── deploy/fabric/                 como um app chega ao Fabric (BOM, instalador, publicação)
├── tests/                         testes do repositório inteiro (arquitetura, paridade, deploy)
├── docs/                          ADRs, KB, planejamento, esta aula
└── .releases/                     o BOM de cada release de app
```

```mermaid
flowchart TD
    APP["apps/field-automation/field-sync-job<br/>(lê ambiente, monta, executa)"]
    PROD["products/field-automation<br/>(regras do campo)"]
    DOM["libs/domains<br/>workflow-execution · incremental-processing · artifact-lifecycle"]
    CAP["libs/capabilities<br/>document-rendering · tabular-export · templating"]
    INT["libs/integrations<br/>arcgis · fabric · notifications"]
    PLAT["libs/platform<br/>configuration · observability · http · time"]

    APP --> PROD
    APP --> DOM
    APP --> CAP
    APP --> INT
    APP --> PLAT
    PROD --> DOM
    PROD --> CAP
    PROD --> INT
    PROD --> PLAT
    DOM --> CAP
    DOM -. "só pela camada adapters" .-> INT
    DOM --> PLAT
    CAP --> PLAT
    INT --> PLAT
```

As setas só descem. Quanto mais embaixo, mais genérico, mais estável e mais gente depende. Quanto
mais em cima, mais específico e mais rápido muda.

Três ideias resumem o desenho:

1. **Unidades com um papel só**, cada uma com manifesto (`unit.yaml`), dono e versão própria.
2. **Dependência só para baixo**, fiscalizada por ferramenta, não por boa vontade.
3. **Dentro de cada unidade, Ports & Adapters**: a regra não sabe se o dado vem de Spark, delta-rs,
   SQLite ou memória.

---

## 3. Os conceitos, um por um

### 3.1 Unidade

A **unidade** é o tijolo do monorepo: uma pasta com `unit.yaml`, um pacote (um wheel, em Python),
testes próprios, README e versão própria. Hoje há 13: o app, o produto e onze libs.

O `unit.yaml` do produto, como exemplo:

```yaml
id: field-automation
kind: product
product: field-automation
language: python
lifecycle: pilot
owners: ["@moura-erm", "@samuel-matos-erm", "@Yuri-Stavel"]
depends_on: ["workflow-execution", "incremental-processing", "artifact-lifecycle", "document-rendering",
             "tabular-export", "templating", "arcgis", "notifications", "platform", "fabric"]
stages: ["sync_changes", "build_outputs", "commit_outputs"]
```

| Campo | O que diz | Para que serve |
|---|---|---|
| `id` | nome em kebab-case | aparece em `depends_on`, no `dev affected`, nas labels de issue |
| `kind` | o papel (3.2) | decide de quem a unidade pode depender (seção 4) |
| `product` | dono de negócio | obrigatório em `app` e `product`, proibido em `libs/` |
| `lifecycle` | `production`, `pilot`, `prototype`, `deprecated` | app `production` não pode depender de `prototype` |
| `owners` | quem aprova | gera o `CODEOWNERS` |
| `depends_on` | dependências diretas | gera o `.importlinter` e o grafo de afetados |
| `stages` | etapas de `application/` (só `domain` e `product`) | gera um contrato de camadas entre as etapas |
| `pure_modules` | submódulos sem I/O (só `integration`) | o que `application/` e `ports/` de outros podem importar |
| `runtime` | `fabric-job`, `fastapi-api`, `react-web`… (só `app`) | escolhe o template e o jeito de empacotar |
| `data.tables_owned` | tabelas que a unidade grava | quem é dono de cada tabela |

Por que um manifesto **por unidade** e não um arquivo central (ADR 012): com vários produtos, um
arquivo central vira conflito de merge e obriga o dono de um produto a editar o manifesto dos
outros. Ao lado do código, cada dono edita só o seu. Os próprios `unit.yaml` têm a plataforma no
CODEOWNERS: ninguém se coloca como dono e aprova o próprio PR.

### 3.2 Os tipos de unidade (`kind`)

Esta é a parte mais importante da aula. Cada tipo responde a uma pergunta diferente.

| Tipo | Pasta | Responde | Exemplos de hoje | Não entra |
|---|---|---|---|---|
| **platform** | `libs/platform` | "o que **todo** app precisa para existir?" | ler ambiente, `.env`, log, contexto de log, retentativa HTTP sem vazar credencial, TLS do sistema, `utc_now` | regra de negócio; cliente de sistema externo |
| **integration** | `libs/integrations/<sistema>` | "como se fala com **este** sistema externo?" | `davbr_arcgis` (REST, token, modelos `PolledFeature`), `davbr_fabric` (Spark, OneLake, Key Vault), `davbr_notifications` (SES, Power Automate) | quando ou por que chamar; vocabulário de produto |
| **capability** | `libs/capabilities/<mecanismo>` | "que **mecanismo** técnico serve a qualquer produto?" | PDF a partir de layout JSON, Excel/CSV em bytes, tokens `{campo}` em texto | dado de negócio; tabela; onde gravar |
| **domain** | `libs/domains/<conceito>` | "que **garantia de negócio** genérica, com estado, vale para vários produtos?" | lease com fencing (não rodar duas vezes), checkpoint com CAS (não perder nem repetir mudança), rastreio de arquivo entregue | vocabulário de um produto (survey, layer, COC) |
| **product** | `products/<produto>` | "o que é **só deste** produto?" | o que é um workflow de campo, como achar o registro raiz de um repeat, quando mandar e-mail | código que outro produto usaria |
| **app** | `apps/<produto>/<app>` | "o que **sobe** e como é montado?" | ler o ambiente, escolher Spark ou delta-rs, montar adapters, CLI, notebooks | regra de negócio |
| **web** | `libs/web` | pacotes TypeScript compartilhados | `@davbr/erm-design-system` | telas de produto |

**Atenção a uma palavra com dois sentidos: "domínio".**

- `libs/domains/` é um **tipo de unidade**: regra de negócio **genérica** (execução de workflow,
  checkpoint, artefato).
- `domain/` é uma **camada dentro** de qualquer unidade em camadas: as entidades e regras puras
  **daquela** unidade. O produto de campo tem `domain/` (o `ChangeSet`, o `SurveyMappingConfig`);
  o `davbr_workflow_execution` também tem `domain/` (a `WorkflowLease`, o `WorkflowDescriptor`).

Quando alguém perguntar "isso é domínio?", devolva: "domínio-unidade (genérico, em `libs/domains`) ou
domínio-camada (puro, dentro da unidade)?".

#### Como diferenciar `capability` de `domain`

As duas são genéricas. A diferença é **estado e invariante de negócio**:

- o motor de PDF recebe um layout e dados e devolve bytes. Não guarda nada, não tem tabela, não tem
  regra do tipo "nunca deixe acontecer X". É **capability**;
- o checkpoint guarda até onde um fluxo já foi, tem tabela própria e garante "não avance para trás,
  não grave por cima de quem gravou antes de você" (CAS com versão). É **domain**.

#### Como diferenciar `integration` de `capability`

- **integration** fala com **um sistema externo específico** e carrega o vocabulário dele (layer,
  `objectid`, `FeatureServer`). Trocar o ArcGIS por outro sistema é trocar a integração;
- **capability** é um mecanismo que não depende de sistema externo nenhum (gerar PDF é igual em
  qualquer lugar).

### 3.3 App e composition root

O **app** é o único lugar que sabe "estou no Fabric, uso delta-rs, mando e-mail pela AWS". Ele:

1. **lê o ambiente**: só em `settings.py` (há gate para isso);
2. **monta as peças concretas** (o *composition root*): em `wiring/`, uma fábrica por assunto;
3. **oferece pontos de entrada**: CLI, notebook, handler HTTP.

O resto do sistema recebe as peças prontas por construtor (**injeção de dependência**). Por isso o
produto e as libs rodam nos testes com fakes em memória, sem Fabric e sem ArcGIS.

A regra prática: **se um arquivo do app passa de 300 linhas, provavelmente tem regra de negócio
nele**, e ela pertence ao produto. Hoje nenhum arquivo do app passa de 300 linhas.

### 3.4 Porta (port) e adaptador (adapter)

- **Porta** é uma interface (`typing.Protocol`) que diz **o que** a unidade precisa do mundo de
  fora: `PollingPort` ("me diga o que mudou nesta layer"), `UpdateCheckpointPort`,
  `ReportExportPort`.
- **Adapter** é a implementação concreta numa tecnologia: `DeltaCheckpointStore` (Spark),
  `DeltaRsCheckpointStore` (delta-rs), `SQLite3CheckpointStore`, os de memória.

**A porta pertence a quem usa** (ADR 008). O produto declara `UpdateCheckpointPort` porque é ele que
precisa de checkpoint no formato dele; a lib de checkpoint declara `CheckpointStorePort` no formato
genérico dela; e uma **ponte** em `adapters/` do produto converte um no outro
(`UpdateCheckpointStore`). Assim a lib nunca conhece o vocabulário do produto.

A única exceção registrada é o e-mail (ADR 018), na seção 9.

### 3.5 Caso de uso, command, handler

Dentro de `application/`:

- **caso de uso / serviço**: coordena domínio e portas para cumprir um objetivo ("varrer as layers,
  montar o changeset, gerar saídas, avançar o checkpoint"). Não sabe qual tecnologia está do outro
  lado das portas;
- **command**: um pedido de ação, só dados (`ProcessWebhookCommand`);
- **handler**: recebe um command e chama o serviço certo.

### 3.6 Etapa (stage)

O produto de campo tem três **etapas** em `application/`, de cima para baixo:

| Etapa | O que faz | Pode importar |
|---|---|---|
| `sync_changes` | descobre o que mudou e orquestra a rodada | `build_outputs`, `commit_outputs` |
| `build_outputs` | monta os dados de cada saída, gera PDF/Excel, envia e-mail | `commit_outputs` |
| `commit_outputs` | grava o CSV de volta no Survey123, lookup | nenhuma das duas |

É o mesmo princípio das camadas, aplicado entre partes de um pacote grande. Serve para duas coisas:
duas pessoas trabalham em etapas diferentes sem conflito, e, se um dia uma etapa precisar de release
próprio, ela sai como pacote **sem refatorar** (o grafo já está limpo).

### 3.7 Módulo puro (`pure_modules`)

Uma integração pode declarar submódulos **sem I/O** que outros podem usar fora de `adapters/`:

- `davbr_arcgis`: `attributes`, `models`, `ports`;
- `davbr_notifications`: `models`, `ports`.

Exemplo: o campo é, por definição, um produto ArcGIS, então `application/` do campo usa
`PolledFeature` (um dataclass) de `davbr_arcgis.models`. O **cliente REST** do ArcGIS, que faz rede,
só pode ser importado por `adapters/` e pelo app.

### 3.8 Ciclo de vida (`lifecycle`)

| Valor | Significa | Regra |
|---|---|---|
| `production` | roda em produção, com release | não depende de `prototype` |
| `pilot` | código real, API ainda pode mudar | as libs novas nascem assim; viram `production` no primeiro release |
| `prototype` | experimento, sem consumidor de produção | o design system está aqui até o primeiro site |
| `deprecated` | vai sumir | nenhuma hoje (os 9 pacotes antigos saíram na SPEC-RM-60); fica fora das regras de camada |

### 3.9 Fecho, BOM e release

- **Fecho** de um app: o app mais todas as unidades de que ele depende, direta ou indiretamente.
  O `field-sync-job` tem 13 wheels no fecho.
- **BOM** (*bill of materials*): `.releases/<app>.json`, a lista exata de wheel, versão e sha256 do
  fecho de um release. O notebook instala **o BOM**, conferindo o hash.
- **Release**: `dev release <app>` testa o fecho, sobe a versão do app, faz o build e grava o BOM.

Detalhe na seção 11.

---

## 4. A regra entre unidades (D1)

### 4.1 A tabela

O `tooling` valida o `depends_on` de cada `unit.yaml` contra esta tabela
(`tooling/src/davbr_tooling/manifest.py`, `ALLOWED_DEPENDENCY_KINDS`):

| A unidade é… | …pode depender de |
|---|---|
| `platform` | `platform` |
| `integration` | `platform` |
| `capability` | `platform`, `capability` |
| `domain` | `platform`, `capability`, `integration` (esta, só pela camada `adapters/`) |
| `product` | `platform`, `capability`, `integration`, `domain` |
| `app` | tudo, menos outro app |
| `web` (TypeScript) | `web` |

E o que **nunca** acontece:

- **produto não importa produto**;
- **integração e capability não importam domain**;
- **o `domain/` (camada) de qualquer unidade não importa integração nenhuma**;
- ciclo de dependência (o tooling detecta).

### 4.2 Por que cada regra existe

| Regra | Se não existisse |
|---|---|
| Produto não importa produto | O ESG importaria uma função do campo "só desta vez", e uma mudança no campo quebraria o ESG. Dois produtos acoplados não têm mais release independente. Se dois produtos precisam da mesma coisa, ela sobe para `libs/` |
| Integração não importa domain | O cliente do ArcGIS passaria a saber o que é checkpoint. Trocar ou atualizar a API do ArcGIS arrastaria regra de negócio junto |
| Capability não importa domain | O motor de PDF passaria a depender de tabela de rastreio. Uma API que só quer gerar PDF levaria Delta e Spark |
| Domain só usa integração em `adapters/` | O checkpoint ficaria preso ao Spark. Com a regra, um site com SQLite usa o mesmo checkpoint sem Spark (os adapters Spark só carregam quando importados) |
| `domain/` sem integração, sem relógio, sem disco | A regra pura deixaria de ser testável sem infraestrutura e passaria a depender de quando roda. `generated_at` é injetado, não lido de `datetime.now` |
| Sem ciclo | Duas unidades em ciclo são uma unidade só, com dois nomes |

### 4.3 A exceção de transição (encerrada)

Enquanto os pacotes antigos existiram, um pacote `deprecated` podia depender de unidade nova de
`platform`, `integration` ou `capability` (nunca de `domain`). Foi o que permitiu mover o código
aos pedaços, onda a onda. A exceção saiu do `tooling` junto com os pacotes, na SPEC-RM-60: hoje a
D1 vale inteira, para toda unidade.

### 4.4 A árvore de decisão "onde ponho este arquivo?"

```mermaid
flowchart TD
    A[Arquivo novo] --> B{Sobe sozinho?<br/>main, handler, notebook,<br/>lê ambiente, monta peças}
    B -->|sim| APP[apps/produto/app]
    B -->|não| C{Passa nas 4 perguntas?}
    C -->|não| PROD[products/produto]
    C -->|sim| D{Fala com um sistema externo?}
    D -->|sim| INT[libs/integrations]
    D -->|não| E{Tem estado e garantia de negócio genérica?<br/>lease, checkpoint, artefato}
    E -->|sim| DOM[libs/domains]
    E -->|não| F{Todo app precisa?<br/>config, log, http, tempo}
    F -->|sim| PLAT[libs/platform]
    F -->|não| CAP[libs/capabilities]
```

**As quatro perguntas** (ADR 008). Um código vai para `libs/` quando responde "sim" a todas:

1. a API não carrega vocabulário de produto (nada de `survey`, `layer`, `COC` na assinatura)?
2. outro tipo de produto da fila usaria?
3. dá para testar sozinho?
4. tem dono?

Na dúvida, prefira `libs/` **quando mover depois sairia caro** (a API pública seria quebrada por
todos os consumidores) e o produto **quando a abstração ainda é palpite** (nenhum segundo consumidor
à vista). Em geral, começar no produto e promover depois é o erro mais barato.

---

## 5. A regra dentro de uma unidade: camadas e etapas

### 5.1 As camadas

```mermaid
flowchart LR
    ADP[adapters] --> APL[application]
    ADP --> PRT[ports]
    APL --> PRT
    APL --> DOM[domain]
    PRT --> DOM
    DOM -. nunca .-> ADP
    APL -. nunca .-> ADP
```

| Camada | O que é | Pode importar | Exemplo no campo |
|---|---|---|---|
| `domain/` | **o que** o negócio é: entidades, valores, regras puras. Sem I/O, sem relógio, sem rede | só `domain/` e a stdlib | `ChangeSet`, `SurveyMappingConfig`, `PolledChange`, `UpdateCheckpoint` |
| `ports/` | interfaces do que a unidade precisa de fora | `domain/` | `PollingPort`, `ReportExportPort`, `UpdateCheckpointPort` |
| `application/` | **como** um caso de uso acontece | `domain/`, `ports/`, módulos puros de integração | `TimerUpdateCheckOrchestrator`, `SurveyMappingOrchestrator` |
| `adapters/<tecnologia>/` | implementação concreta de uma porta | tudo acima, mais clientes de integração e bibliotecas de I/O | `adapters/onelake/`, `adapters/spark/`, `adapters/arcgis/` |

O ganho prático:

1. **Testa sem infraestrutura.** A suíte inteira (mais de 4000 testes) roda na máquina em minutos,
   sem Fabric e sem ArcGIS, porque `domain/` e `application/` recebem fakes.
2. **Troca de tecnologia não toca regra.** Spark para delta-rs, ou Power Automate para SES, mexe só
   em `adapters/` e no `wiring/` do app. Foi exatamente o que aconteceu com o e-mail (rota AWS com
   failover) e com o motor Delta (Fase 3).
3. **Produto novo pega só o que precisa.** Instalar `davbr_incremental_processing` não traz Spark.

### 5.2 Pastas que aparecem além das camadas

| Pasta | Onde | O que é |
|---|---|---|
| `adapters/memory/` | libs de domain | implementações em memória: o modo local do app usa os logs em memória, e os testes de quem consome a lib também (C18; antes se chamava `testing/`) |
| `adapters/spark/`, `adapters/delta_rs/` | libs de domain e produto | os dois motores Delta, irmãos (ADR 016) |
| `models/`, `clients/` | integrations | estruturas do sistema externo (puras) e quem faz a chamada de rede |
| `workflows/` | produto | o que é um workflow: config, registro, carregador, schema, validação, template em branco, prévia |
| `wiring/`, `commands/`, `entrypoints/`, `notebooks/` | app | montagem, comandos da CLI, bordas HTTP, notebooks do Fabric |

### 5.3 Etapas (o caso do produto)

O contrato de etapas é gerado do campo `stages` do `unit.yaml`. Hoje é linear:
`sync_changes > build_outputs > commit_outputs`. Um exemplo de por que isso importa: na SPEC-RM-41,
ao dividir o orquestrador do timer, o módulo `email_outcome` ia para `build_outputs`, mas ele herda o
estado do timer (`sync_changes`). O contrato reprovou, e o módulo ficou em `sync_changes`. **A regra
achou o erro de desenho antes da revisão humana.**

---

## 6. Quem fiscaliza as regras

Regra que depende de boa vontade apodrece. Aqui cada regra tem um fiscal automático.

| Regra | Fiscal | Quando roda |
|---|---|---|
| `depends_on` respeita D1, sem ciclo, `production` não depende de `prototype`, `stages` e `pure_modules` existem | `dev check` (validação do manifesto) | hook, CI (`architecture`) |
| Imports respeitam `depends_on`, camadas, etapas, `domain/` sem integração, integração com I/O só em `adapters/` | `.importlinter`, **gerado** do manifesto por `dev gen` (33 contratos hoje) | `dev check`, CI |
| Gerados em dia (`.importlinter`, `CODEOWNERS`) | `dev check` compara com o que `dev gen` geraria | CI |
| Tipos | `mypy` (dentro do `dev check`) | CI |
| API pública de cada unidade | um teste por unidade trava o `__all__` (`test_<pacote>_public_api.py`) | testes |
| Comportamento não muda na refatoração | `tests/paridade` (goldens de rodadas inteiras) | CI (`parity`) |
| Identificadores em inglês, comentários em português | `tests/architecture/test_convencao_de_idioma.py` | testes |
| Só o `settings.py` lê ambiente; leaf recebe valor por construtor | `test_configuracao_nos_leafs.py` e o `git grep` da SPEC-RM-50 | testes |
| Notebook só chama a API do app, não monta adapter | `test_notebooks_boundary.py`, `test_notebooks_chamam_api_real.py` | testes |
| Renderizador de PDF não usa privado do motor | `test_renderizador_sem_acesso_privado.py` | testes |
| Dependência usada está declarada no pyproject | `test_so_depende_do_core_declarado` (produto) e similares | testes |
| Segurança | `bandit` contra `.bandit-baseline.json` (achado novo reprova) | CI (`security`) |
| Workflow de exemplo válido | `validate_workflows.py` contra o schema | CI, pre-commit |
| Estrutura de deploy | `deploy/fabric/validate_structure.py` | CI, pre-commit |
| Dono revisa | `CODEOWNERS` gerado dos `owners`; ruleset da `main` exige revisão | PR |

O fluxo de um PR (ADR 009): branch curta a partir da `main`, PR pequeno direto na `main`, check
agregado `ci-ok`, revisão do CODEOWNERS, squash. O CI roda os testes **das unidades afetadas**
(`dev affected`, a partir do manifesto e do `git diff`), não do repositório inteiro, salvo mudança
global (`uv.lock`, por exemplo).

---

## 7. Tour pelas unidades de hoje

Abreviações usadas no código e nos docs: **PL** platform, **FA** field-automation, **WE**
workflow-execution, **IP** incremental-processing, **AL** artifact-lifecycle, **DR**
document-rendering.

### 7.1 `libs/platform` — `davbr_platform`

`configuration` (o parser único de ambiente `env_str`/`env_bool`/`env_int`, o `.env`, `host_of`),
`observability` (logging, contexto de log, captura da rodada em `run_logs`, perfil de ports),
`http` (retentativa sem credencial no log, debug, TLS pelo trust store do sistema), `time.utc_now`,
`naming` (regra do namespace de tabela).

**Por que é um pacote só** (ADR 013): todo app usa todos os submódulos, e cada wheel a mais é mais um
arquivo no Fabric. **Risco**: virar o novo `davbrcore`, onde tudo que "parece genérico" cai (R7). A
defesa é o README com "o que não entra" e o CODEOWNERS da plataforma em toda entrada.

### 7.2 `libs/integrations`

| Unidade | O que tem | Módulos puros |
|---|---|---|
| `davbr_arcgis` | token OAuth2, polling e `extractChanges`, consulta a layers, anexos, conteúdo do Survey123, listas de escolha do formulário, modelos e atributos | `attributes`, `models`, `ports` |
| `davbr_fabric` | runtime (Spark, token do OneLake), OneLake (`fs` por `notebookutils`), Delta (`table_bootstrap`: `CREATE TABLE IF NOT EXISTS` por adapter), segredos (cadeia Key Vault → JSON → ambiente) | — |
| `davbr_notifications` | contrato `EmailSenderPort` e `EmailSendResult`, canais SES (AWS), Power Automate e failover | `models`, `ports` |

### 7.3 `libs/capabilities`

| Unidade | O que tem | Por que é genérico |
|---|---|---|
| `davbr_templating` | tokens `{campo}` em texto, só stdlib | caminho de arquivo, assunto de e-mail, qualquer texto |
| `davbr_tabular_export` | codec CSV e `ExcelExporter.export(sheets) -> bytes` | não sabe onde gravar; quem grava é o produto |
| `davbr_document_rendering` | motor de PDF: layout JSON, seções, `ReportPdfAdapter.render(layout, RenderData) -> bytes`, lint e schema do layout, `resolve_asset_path` | entrada neutra: `RenderData` (coleções e registros), anexo por referência opaca (`AttachmentRef`), rótulo por `LabelResolver`. O campo converte o survey em `RenderData` no produto |

O motor de PDF é o melhor exemplo de por que a arquitetura existe: antes ele exigia
`layers_data`, `service_url` e `object_id` (formato de survey). Para o ESG gerar um PDF, teria que
fingir que é um survey. A correção (R1, SPEC-RM-23) mudou a API pública **durante** a refatoração,
porque depois seria refatorar todo produto novo junto.

### 7.4 `libs/domains`

| Unidade | Garantia que oferece | Tabelas |
|---|---|---|
| `davbr_workflow_execution` | **um workflow não roda duas vezes ao mesmo tempo** (lease com fencing token e heartbeat); despacho por tipo (`WorkflowDescriptor`, registro de handlers por `str`); agregação do resultado da rodada; logs por execução, por etapa e linha a linha; `WorkflowRunner` | `workflow_leases`, `workflow_execution_logs`, `flow_step_logs`, `run_logs` |
| `davbr_incremental_processing` | **não perder nem repetir mudança** (checkpoint genérico `source_id`/`stream_id`/`cursor`, CAS com versão e fencing, chave injetada por `CheckpointKeyCodec`, mapa de colunas `ColumnMap`) | `update_checkpoints` |
| `davbr_artifact_lifecycle` | **saber o que foi entregue e de onde veio** (`GeneratedFile`, versão `_vN`, hash SHA-256, `ArtifactStorePort`, template de caminho) | `generated_files` |

Cada uma tem adapters Spark, delta-rs, SQLite/SQL e memória, e um **teste de contrato** que roda a
mesma bateria contra todos (divergência conhecida fica como `xfail` estrito com o número do achado).

**Como as tabelas de produção não mudaram:** a lib é genérica (`source_id`, `stream_id`), mas a
tabela em produção tem `survey_id` e `table_id`. O app passa o **codec de chave legado** e o **mapa
de colunas legado** (R4). Produto novo usa os nomes genéricos. E toda lib recebe um `namespace`
(R6): dois produtos no mesmo Lakehouse não misturam tabelas; o campo usa o namespace vazio, que
mantém os nomes de sempre.

### 7.5 `products/field-automation` — `davbr_field_automation`

```text
davbr_field_automation/
├── domain/          change_tracking (ChangeSet), configuration (SurveyMappingConfig), mapping
│                    (MappingEngine), sync_changes (UpdateCheckpoint, PolledChange, chave),
│                    build_outputs (GeneratedFileLog, índice camada.campo -> valor, resultados
│                    do reprocessamento)
├── ports/           polling, consulta, anexos, storage, CSV, Excel, relatório, configuração,
│                    checkpoint, rastreio
├── application/
│   ├── sync_changes/    o timer: fachada TimerUpdateCheckOrchestrator sobre mixins (sonda,
│   │                    varredura, checkpoint, registro raiz, replay, etapas, e-mail), o handler
│   │                    do motor, o mapper para WorkflowDescriptor, webhook, ETL, diagnóstico
│   ├── build_outputs/   fachada SurveyMappingOrchestrator sobre mixins (montagem, relatório,
│   │                    e-mail, rastreio, gravação), ChangeSetBuilder, reprocessamento
│   └── commit_outputs/  CSV de volta no Survey123, lookup
├── adapters/        arcgis (survey -> RenderData, rótulos, anexos, CSV), onelake, filesystem,
│                    spark, polling_state, documents (grava PDF e Excel), as pontes sobre os
│                    motores (incremental_processing, artifact_lifecycle), codec de chave legado
├── workflows/       WorkflowConfig, registro, carregador, montagem da config, registration
│                    (handlers no motor), schemas, validation (schema, lint, resumo, dados de
│                    exemplo, cópias de e-mail), blank_templates, preview
└── pipeline.py      CampoPipeline: a rodada, sobre o que o app injeta
```

Os exemplos saneados de workflow ficam fora do pacote, em `products/field-automation/workflows/`
(schema, `examples/`). **Os workflows de produção moram só no OneLake** (`WORKFLOWS_DIR`, ADR 014).

### 7.6 `apps/field-automation/field-sync-job` — `field_sync_job`

```text
field_sync_job/
├── settings.py          o ÚNICO que lê ambiente (Settings.from_env)
├── vaults.py            qual Key Vault guarda cada segredo
├── settings_summary.py  resumo seguro (presença e host, nunca valor)
├── wiring/              engine (decide o motor uma vez), fabric (URIs abfss://), arcgis,
│                        persistence, observability, artifacts, documents, notifications,
│                        profiling, application (FieldProviders, build_providers)
├── providers.py         porta de entrada: build_providers, FieldProviders
├── main.py              run(): monta, captura o log da rodada, executa o pipeline
├── cli.py               despacha os comandos (run, check-workflow, debug-timer, reprocess...)
├── commands/            diagnostics, observability_report, setup_lakehouse, workflow_check
├── workflow_check.py    fachada da validação do produto (testes e notebooks importam daqui)
├── entrypoints/         webhook e lookup (HTTP; não montados em produção hoje)
└── notebooks/           jobs, setup, smoke, maintenance, diagnostics, validacao
```

### 7.7 `libs/web`, `tooling`, `deploy`, `tests`

- `libs/web/erm-design-system`: identidade visual ERM em TypeScript, `prototype` até o primeiro
  site (workspace pnpm na raiz).
- `tooling/`: a CLI `dev` (`check`, `gen`, `affected`, `test`, `new`, `version`, `bump`, `build`,
  `release`), o schema do `unit.yaml` e os templates `python-lib`, `fabric-job`, `fastapi-api` e
  `react-web`.
- `deploy/fabric/`: `bom_install.py` (instala exatamente o BOM, conferindo sha256), `publish.py`
  (plano e sincronização do Built-in, smoke), `apps.yaml` (terceiros que o Fabric não traz),
  `validate_structure.py`.
- `tests/`: `architecture/` (gates globais), `paridade/` (goldens de rodada inteira), `deploy/`,
  e os testes de repositório que não pertencem a uma unidade (`unit/`, `integration/`, `exposed_api/`).
- **`contracts/` ainda não existe.** Nasce com o primeiro contrato entre processos (o webhook como
  API, OpenAPI). Protocol Python não vai para lá: fica com quem usa.

---

## 8. Uma rodada do job, atravessando o código

```mermaid
sequenceDiagram
    participant NB as notebook jobs/field_sync_job
    participant APP as app: main.run
    participant WI as app: wiring
    participant PIPE as FA: CampoPipeline
    participant TW as FA: TimerWorkflowsOrchestrator
    participant WE as WE: WorkflowRunner + lease
    participant TU as FA: TimerUpdateCheckOrchestrator
    participant SM as FA: SurveyMappingOrchestrator
    participant IP as IP: checkpoint (via ponte do FA)

    NB->>APP: run()
    APP->>WI: build_providers(settings)
    WI->>WI: resolve_engine: spark | delta-rs | local
    WI-->>APP: FieldProviders (portas prontas)
    APP->>APP: instala a captura de log (run_logs)
    APP->>PIPE: run(executor do orquestrador)
    PIPE->>TW: execute_all()
    TW->>WE: run_all(workflows)
    loop cada workflow habilitado
        WE->>WE: sonda has_work (opcional), pega a lease
        WE->>TU: handler.execute(descriptor)
        TU->>IP: lê o checkpoint de cada layer
        TU->>TU: varre as layers (PollingPort), resolve o registro raiz dos repeats
        TU->>SM: build(changeset) e commit(contexto)
        SM->>SM: PDF (DR via ReportExportPort), Excel, e-mail, CSV, rastreio (AL)
        TU->>IP: avança o checkpoint (CAS com versão e fencing)
        WE->>WE: grava logs da execução e das etapas, solta a lease
    end
    APP->>APP: desinstala a captura, devolve o resultado
```

Repare em quem sabe o quê:

- só o **app** sabe que existe Spark ou delta-rs;
- só o **produto** sabe o que é survey, layer e repeat;
- o **motor de execução** sabe de lease e de rodada, mas recebe o workflow como `WorkflowDescriptor`
  (id, tipo, payload opaco) e não conhece o `WorkflowConfig` do campo;
- a **lib de checkpoint** grava `Checkpoint` genérico; a ponte do produto traduz para
  `UpdateCheckpoint`.

**A ordem que protege o dado:** o checkpoint só avança **depois** de as saídas serem gravadas. Se a
rodada cai no meio, a próxima reprocessa a mesma mudança em vez de perdê-la. A guarda de replay
(assinatura da sincronização) evita repetir o que já foi entregue.

---

## 9. Exceções registradas e desvios conscientes

Arquitetura madura não é a que não tem exceção: é a que **sabe** quais tem e por quê.

| Exceção | Por quê | Onde está escrito |
|---|---|---|
| A porta de e-mail é publicada pelo canal (`davbr_notifications.ports.EmailSenderPort`), não por quem usa | o contrato é igual para todo produto e o failover depende dele | ADR 018 |
| `application/` do campo usa `PolledFeature` de `davbr_arcgis.models` | o campo é um produto ArcGIS por definição; o modelo é puro. **Não copiar** em produto que não é ArcGIS | `pure_modules`, R9 |
| Dois motores Delta (Spark e delta-rs) para cada tabela | escolher um muda produção; é decisão com medição, não refatoração | ADR 016, RM-70 (D9) |
| Modo local usa SQLite para checkpoint e lease | o estado persiste entre rodadas locais; os logs e o rastreio são em memória | RM-50 |
| Dois arquivos acima de 600 linhas no produto (`timer_update_check_orchestrator` 611, `email_delivery_service` 603) | o `_check_and_sync` (cerca de 450 linhas) é a sequência da rodada; quebrá-lo seria reescrever, fora de uma divisão sem mudança de comportamento | RM-41 |
| O `field_sync_job.workflow_check` reexporta nomes privados do produto | testes e notebooks os usam; a lógica é do produto | RM-50 |

---

## 10. Como contribuir sem quebrar a arquitetura

### 10.1 Antes de qualquer coisa

```bash
uv sync --all-groups          # sempre com os grupos: sem eles o grupo test some
uv run dev check              # manifesto, gerados, import-linter e mypy
uv run dev test --affected    # testes do que a sua branch tocou
uv run pytest -m paridade -q  # se mexeu no fluxo do campo
```

Convenções: Conventional Commits em português; identificadores em inglês, comentários e docs em
português; sem emoji em código, commit ou PR; sem nome de cliente em lugar nenhum do repositório.

### 10.2 Caso A: mudar algo no campo

1. Ache a camada pela tabela da seção 5. Regra pura vai para `domain/`; coordenação, para a etapa
   certa de `application/`; tecnologia, para `adapters/`.
2. Precisa de algo novo de fora? **Crie a porta em `ports/`** e o adapter em `adapters/`. Monte no
   `wiring/` do app. Nunca importe um cliente de integração em `application/`.
3. Mudou a API pública (`__all__`)? Atualize o teste de API pública no mesmo PR e suba a versão
   (`dev bump field-automation minor`).

### 10.3 Caso B: um produto novo

Exemplo: o pipeline Fabric de catálogo ESG.

```bash
uv run dev new product esg-rating --product esg-rating \
    --depends-on platform fabric workflow-execution incremental-processing tabular-export
uv run dev new app esg-rating/catalog-etl --product esg-rating --runtime fabric-job \
    --depends-on esg-rating platform fabric workflow-execution incremental-processing
uv run dev gen      # .importlinter e CODEOWNERS
uv run dev check
```

Depois:

1. **Vocabulário no produto.** O que é "catálogo", "avaliação", "emissor" fica em
   `products/esg-rating/domain/`. Nada disso sobe para `libs/`.
2. **Reuse as garantias.** Checkpoint: use `davbr_incremental_processing` com
   `SimpleCheckpointKeyCodec` e os nomes de coluna genéricos; **não** copie o codec legado do campo.
   Lease e logs: `davbr_workflow_execution`, registrando o seu handler por tipo (`str`).
3. **Namespace de tabela.** Passe um `namespace` próprio em todo adapter de lib de domínio no
   `wiring/` do app. Sem isso, dois produtos no mesmo Lakehouse misturam tabelas (R6).
4. **Declare as tabelas** que o produto grava em `data.tables_owned` do `unit.yaml`.
5. **Composition root no app**: `settings.py` lê o ambiente, `wiring/` monta, o produto recebe tudo
   por construtor.
6. **Configuração de cliente fora do código**: OneLake ou Key Vault por ambiente; no repositório só
   schema e exemplos sintéticos.
7. **Não importe o campo.** Precisou de algo do campo? Aplique as quatro perguntas: se passar, mova
   para `libs/` (com o dono da lib); se não passar, escreva a sua versão.

### 10.4 Caso C: promover código para `libs/`

1. Responda às quatro perguntas por escrito no PR.
2. Tire o vocabulário de produto da API **antes** de mover (o motor de PDF é o modelo: o produto
   converte o formato dele no formato neutro da lib, num adapter do produto).
3. Mova com `git mv` (o histórico vem junto) e troque o import de **todos** os consumidores no mesmo
   PR, notebooks inclusive (ADR 015). Sem shim, salvo consumidor fora do repositório.
4. A lib nasce `pilot`, com README dizendo o que faz e **o que não faz**, teste de API pública e
   teste de contrato se tiver adapters.

### 10.5 Caso D: uma tabela nova

1. Escolha o dono: a tabela é de quem tem a garantia (uma lib de domínio ou o produto).
2. Escreva o adapter **nos dois motores** enquanto o D9 não for decidido, mais o de memória.
3. O adapter Spark garante a própria tabela (`ensure_table`, sobre `davbr_fabric.delta.table_bootstrap`).
   O `01_setup_lakehouse` do app passa a listá-la em `commands/setup_lakehouse`.
4. Teste de contrato rodando contra todos os adapters.
5. `namespace` desde o primeiro dia.

### 10.6 Caso E: uma integração nova

`dev new integration <sistema>`. Cliente REST, autenticação e modelos do sistema. Declare em
`pure_modules` só o que não faz I/O. Nada de "quando chamar": isso é do produto.

### 10.7 Checklist de revisão de PR

- [ ] O arquivo está na unidade e na camada certas (árvore 4.4 e tabela 5.1)?
- [ ] `dev check` verde, sem editar `.importlinter` ou `CODEOWNERS` à mão?
- [ ] Nenhum `if cliente == ...` e nenhum nome de cliente?
- [ ] Ambiente lido só no `settings.py` do app?
- [ ] API pública mudou? Teste de API e versão atualizados?
- [ ] Mudou comportamento do campo? Paridade verde, ou golden regenerado com justificativa?
- [ ] Adapter novo nos dois motores e no de memória, com teste de contrato?
- [ ] Arquivo do app abaixo de 300 linhas; do produto ou lib abaixo de 600?
- [ ] PR pequeno (a `main` é a base de todos)?

### 10.8 Anti-padrões que a revisão deve barrar

| Anti-padrão | Por que é ruim | O certo |
|---|---|---|
| "Vou pôr no `platform`, é genérico" | o `platform` vira o novo `davbrcore` | as quatro perguntas e o tipo certo (capability? domain?) |
| Pasta `utils/`, `common/`, `core/` ou `adapters/` de topo | lugar sem dono atrai tudo | a unidade que usa |
| Ler `os.environ` numa lib ou no produto | o teste depende da máquina; o valor real some do diagnóstico | valor por construtor, lido no `settings.py` |
| `datetime.now()` em `domain/` | regra que depende de quando roda não é testável | relógio injetado (`utc_now` no app ou na application) |
| Importar o client de integração em `application/` | a regra fica presa à tecnologia | porta em `ports/`, adapter em `adapters/` |
| Produto importando outro produto | release acoplado | promover para `libs/` |
| Copiar o codec ou o mapa de colunas legado do campo num produto novo | perpetua o formato antigo | nomes genéricos |
| Notebook com regra de negócio | não tem teste, não tem revisão de verdade | caso de uso no produto; o notebook só chama |

---

## 11. Versão, build, release e deploy

### 11.1 Versão independente por unidade (ADR 002)

Cada unidade tem a sua versão no próprio `pyproject.toml`. `dev bump <unidade> minor` mexe em um
arquivo só. As dependências internas são **sem pino** (o workspace e o `uv.lock` resolvem), então
subir uma lib não obriga ninguém a editar a declaração.

O número **não** é o que garante segurança. A segurança vem de duas coisas: o release testa o fecho
inteiro do app antes de subir, e as fronteiras limitam o raio de explosão de uma mudança.

### 11.2 Um lock só, Python 3.13 (ADR 010)

Um workspace `uv` e um `uv.lock` para o repositório inteiro: uma versão de cada biblioteca externa,
uma atualização de segurança para todos. Produto ganha lock próprio só se o `uv lock` não resolver,
e com ADR.

### 11.3 Do código ao Fabric

```text
uv run dev release field-sync-job patch   testa o fecho e a paridade, sobe o app, ensaia o build
                                          e grava .releases/field-sync-job.json (sem hash)
PR com o bump e o manifesto               o CI constrói os wheels uma vez (Linux), guarda o
                                          artefato e simula a promoção
merge na main                             release.yml: não constrói nada; acha o artefato da
                                          árvore, confere e cria a tag field-sync-job@X.Y.Z
                                          e o GitHub Release
homologação e produção (manuais)          publica no Built-in e roda o smoke; o mesmo artefato
```

- **Sobe o fecho inteiro**, inclusive o que não mudou de número: o incidente de 2026-09-01 foi um
  wheel com o mesmo número e conteúdo diferente. O BOM (no artefato e no GitHub Release) tem o
  sha256 de cada wheel, e o `bom_install.py` recusa wheel que não confere.
- **Apaga** os wheels antigos das nossas unidades; **preserva** terceiros (`reportlab`).
- **Ambientes são promoção do mesmo artefato**, não builds diferentes.
- O app sobe de versão **só** no release. Publicar um wheel solto fora de um release é o jeito de
  quebrar produção em silêncio.

---

## 12. Como a arquitetura escala

### 12.1 Mais produtos

Um produto novo custa: um `products/<p>` e um `apps/<p>/<app>`, gerados pelo `dev new`, mais a
regra dele. Ele **reaproveita** platform, integrações, capabilities e domains sem copiar. As
simulações da fila:

| Produto | Usa | Não usa | Atende? |
|---|---|---|---|
| Novo cliente de campo | só configuração (workflow JSON no OneLake) | código novo | sim; `if cliente` no código é defeito |
| Pipeline Fabric de catálogo ESG | platform, fabric, workflow-execution, incremental-processing, tabular-export | arcgis, field-automation | sim, com namespace e checkpoint genérico (prontos) |
| API web com PDF (ESG) | platform, document-rendering, notifications, artifact-lifecycle | arcgis, Spark | sim desde a entrada neutra do motor de PDF (RM-23) |
| Site | erm-design-system | Python | sim |

### 12.2 Mais pessoas

- **Dono por unidade** (CODEOWNERS gerado): o time do ESG aprova o ESG; a plataforma aprova as libs.
- **Arquivos pequenos e etapas com contrato**: duas pessoas trabalham no mesmo produto sem conflito.
- **PR pequeno direto na `main`** (trunk-based): trabalho de um produto não espera o de outro.

### 12.3 Mais CI

O CI roda só as unidades afetadas pelo diff, pelo grafo do manifesto. A ADR 011 fixa o gatilho para
trocar a ferramenta própria pelo **moon** (cache e grafo de tarefas): CI de PR acima de 15 minutos.

### 12.4 Mais dados

- Toda lib de domínio aceita `namespace`: vários produtos no mesmo Lakehouse sem colidir.
- O checkpoint genérico aceita qualquer `source_id`/`stream_id`, com chave e colunas injetadas.
- Adapters para Spark, delta-rs, SQL e memória: o produto escolhe o motor pelo ambiente.

### 12.5 Mais isolamento (microserviço)

ADR 003: microserviço é **opção de extração caso a caso, não meta**. O desenho já tem as costuras
para extrair: portas (`Protocol`) viram contrato de rede, o `WorkflowRunner` recebe descritores
opacos, as fronteiras estão travadas. Extrair tudo por princípio entregaria um **monólito
distribuído**: o mesmo acoplamento, agora com latência e falha parcial.

Para isolamento contratual de cliente, a ADR 014 prevê: o produto daquele cliente vai para
repositório próprio e consome `libs/` por feed interno.

---

## 13. Riscos, custos e o que fazer com eles

| # | Risco ou custo | Estado | Mitigação |
|---|---|---|---|
| R1 | motor de PDF com entrada em formato de survey | **resolvido** (RM-23: `RenderData`) | — |
| R2 | renderizadores usando privado do motor | **resolvido** (`RenderContext`; gate `test_renderizador_sem_acesso_privado`) | — |
| R3 | `barcodes.py` nasceu do ID da amostra do COC | **aberto**: o módulo ainda descreve amostra em comentários e textos | revisar quando um segundo produto usar a seção `barcode_list` |
| R4 | generalizar checkpoint e artefato sem mudar tabela | **resolvido** (codec e mapa de colunas injetados; teste trava a linha gravada) | — |
| R5 / D9 | dois motores Delta: todo adapter em dobro, divergências | **aberto, por decisão** | teste de contrato comum; escolher com medição na RM-70 |
| R6 | tabelas sem namespace | **resolvido** (`namespace` em todo adapter) | — |
| R7 | `davbr_platform` virar depósito | **permanente** | README "o que não entra", CODEOWNERS da plataforma |
| R8 | lib desenhada sem segundo consumidor | **permanente** | revisar API olhando a fila; porta irmã para canal novo |
| R9 | copiar o uso de modelos ArcGIS em `application/` | **permanente** | regra escrita; só produto "do sistema" usa |
| R10 | produto num pacote só (cerca de 12 mil linhas) | **controlado** | contratos de etapa; separar quando precisar de release próprio |
| — | um lock só: um conflito de dependência trava todos | baixo hoje | lock próprio com ADR, se provado |
| — | trunk-based: erro que passe pelo CI cai na base de todos | inerente | PR pequeno, gates fortes, flag para trabalho incompleto |
| — | o histórico do git ainda tem dado de cliente | **aberto** | reescrever o histórico é decisão do dono |
| — | regra de negócio em notebook de manutenção | **aberto** | spec própria (próxima etapa) |
| — | paridade cobre os caminhos dos goldens, não todos | inerente | caracterização antes de mexer em caminho sem golden |

### O custo honesto da arquitetura

- **Mais arquivos e mais indireção.** Achar "onde acontece" exige saber as camadas. Esta aula e o
  mapa da KB existem para isso.
- **Mais wheels no deploy** (13 hoje). Compensado pelo deploy por fecho, com BOM e hash.
- **Ponte entre formatos** (produto ↔ lib). É o preço de a lib não conhecer o produto.
- **Adapters em dobro** até o D9.

---

## 14. Perguntas difíceis, com resposta

**"Por que monorepo e não um repositório por produto?"**
Porque o que os produtos compartilham (checkpoint, lease, PDF, e-mail, Fabric) é muito e muda junto
com quem usa. Num repositório por produto, cada mudança de lib vira release, publicação em feed e
atualização em N repositórios. No monorepo, a mudança e todos os consumidores entram no mesmo PR, com
os testes de todos. A exceção (cliente com exigência contratual de isolamento) está prevista na
ADR 014.

**"Monorepo não vira um monólito?"**
Não, se as fronteiras forem fiscalizadas por ferramenta. Aqui são: 33 contratos de import gerados
do manifesto, regra D1 validada, CODEOWNERS por unidade, versão e release por unidade. Monólito é
quando qualquer coisa importa qualquer coisa; aqui um import errado reprova o CI.

**"Por que não microserviços?"**
Ver 12.5 e ADR 003. Temos as costuras para extrair; extrair sem motivo é pagar rede, falha parcial e
operação por um acoplamento que continuaria lá.

**"Por que o produto de campo é um pacote só, com 12 mil linhas?"**
ADR 013. Cada wheel a mais é mais um arquivo no Fabric e mais um ponto de incidente de deploy. O
paralelismo vem das pastas, dos contratos de etapa e do CODEOWNERS. Se uma etapa precisar de
release próprio, ela sai como pacote sem refatorar.

**"Por que tantas libs pequenas, então?"**
Porque cada lib tem um consumidor diferente em potencial e uma razão diferente para mudar: o PDF
muda com layout, o checkpoint com garantia de dado, o ArcGIS com a API da Esri. Um pacote "core"
com tudo fazia o ESG levar o ArcGIS junto.

**"Por que a porta é de quem usa? Não é duplicação?"**
É de propósito. Se a lib de checkpoint impusesse o formato do campo, o ESG gravaria `survey_id`. Com
a porta do lado de quem usa e uma ponte no adapter, a lib fica genérica e cada produto fala a
própria língua. A única exceção (e-mail) está registrada e justificada (ADR 018).

**"Por que manter Spark e delta-rs ao mesmo tempo?"**
Escolher um muda o comportamento de produção (lease, CAS, lote de etapas divergem). Refatoração
estrutural não decide isso. O custo em dobro é conhecido e temporário, com teste de contrato comum
até a decisão D9 (ADR 016).

**"Por que não usar o moon ou o Nx desde já?"**
ADR 011. A ferramenta própria resolve afetados, geração e release sem dependência nova. O gatilho
para trocar está escrito (CI de PR acima de 15 minutos), e o manifesto `unit.yaml` continua sendo a
fonte das regras com qualquer ferramenta.

**"O que impede alguém de furar a arquitetura?"**
Os fiscais da seção 6. Furar exige editar o `unit.yaml` (que tem a plataforma como dona no
CODEOWNERS) ou o gerado (que o `dev check` detecta). O que a ferramenta não pega (lugar errado para
uma regra, abstração prematura) é o papel da revisão, com o checklist 10.7.

**"Como sei que a refatoração não mudou o comportamento?"**
Paridade: rodadas inteiras do campo gravadas como golden antes da refatoração e comparadas a cada
commit. Mais de 4000 testes, bandit contra baseline e smoke no Fabric (homologação) antes de
produção. Os pontos em que o comportamento mudou de propósito (achados A11, A12, A13) foram
corrigidos em commits próprios, antes dos movimentos.

**"E se um produto novo precisar de algo que só o campo tem?"**
As quatro perguntas. Se for genérico, sobe para `libs/` com o vocabulário removido (como o motor de
PDF). Se não for, o produto novo escreve a dele. Nunca importa o campo.

**"Onde fica a configuração de cada cliente?"**
Fora do código: workflows no OneLake de cada ambiente (`WORKFLOWS_DIR`), segredos no Key Vault (um
por sistema, mapa em `vaults.py`). No repositório, só schema e exemplos sintéticos (ADR 014).

**"Quanto custa um produto novo?"**
O esqueleto sai em minutos (`dev new product`, `dev new app`). O custo real é a regra do produto e o
`wiring/` do app. O que o campo levou meses para acertar (não rodar duas vezes, não perder mudança,
rastrear o que foi entregue, PDF a partir de JSON) vem pronto.

**"O que acontece se o Fabric mudar ou sair?"**
O Fabric está concentrado em `davbr_fabric`, nos adapters Spark e delta-rs das libs de domínio e no
`wiring/` do app. As regras e os casos de uso não mudam. Os adapters SQLite, SQL e memória já
existem e são exercitados no CI, o que mostra que as libs não dependem do Fabric.

**"Qual o maior risco hoje?"**
Três: decidir o motor Delta (D9) antes que a divergência cresça; a regra de negócio que ainda mora
em notebook de manutenção; e o dado de cliente no histórico do git.

---

## 15. Glossário e onde ler mais

| Termo | Significado |
|---|---|
| Unidade | pasta com `unit.yaml`, pacote, testes e versão próprios |
| `kind` | papel da unidade: platform, integration, capability, domain, product, app, web |
| Composition root | o lugar que monta as peças concretas: o `wiring/` do app |
| Porta / adapter | interface do que se precisa / implementação numa tecnologia |
| Ponte | adapter do produto que traduz o formato do produto para o da lib |
| Etapa | parte de `application/` com contrato de camada próprio |
| Módulo puro | submódulo de integração sem I/O, importável fora de `adapters/` |
| Fecho | o app e todas as suas dependências |
| BOM | lista de wheels, versões e sha256 de um release |
| Paridade | goldens de rodada inteira que provam que a refatoração não mudou comportamento |
| Namespace | prefixo que separa as tabelas de cada produto no mesmo Lakehouse |
| Lease / fencing token | trava de workflow com número crescente que invalida um dono antigo |
| CAS | gravação condicionada à versão esperada; impede sobrescrever quem gravou antes |
| Checkpoint | até onde um fluxo já processou |
| Changeset | o que mudou numa layer e nos repeats desde o checkpoint |
| Workflow | JSON que diz o que observar e que saídas gerar |
| Layer / repeat | tabela do ArcGIS / tabela filha de perguntas repetidas |

Leitura, na ordem:

1. [ADRs 008 a 018](../kb/decisoes/README.md): as decisões, com opções e consequências.
2. [Mapa do código](../kb/mapa-codigo.md): onde está cada coisa hoje.
3. [Guia da estrutura alvo](../planning/refatoracao-monorepo/guia-estrutura-alvo.md): cada unidade,
   arquivo por arquivo, e as simulações.
4. [Decisão de desenho](../planning/refatoracao-monorepo/decisao-desenho-monorepo-multiproduto.md):
   a árvore completa e as correções C01 a C23.
5. [Status das specs](../planning/refatoracao-monorepo/specs/README.md): o que cada onda fez e o
   que falta.
6. [Versionamento e deploy](../versionamento-e-deploy.md) e [deploy/fabric](../../deploy/fabric/README.md).
7. O README de cada unidade: o que ela faz e, principalmente, o que **não** faz.

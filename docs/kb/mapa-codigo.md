---
tags: [mapa, arquitetura]
status: ativo
escopo: plataforma
resumo: Onde fica cada coisa no monorepo e quem pode importar quem
cobre: []
---

# Mapa do código

> Objetivo: alguém (ou a IA) acha o módulo certo sem varrer o repositório inteiro.
> `cobre: []` de propósito — isto é um mapa, não deriva de um caminho de código só.
> Detalhe de taxonomia e fronteiras: [../ARQUITETURA.md](../ARQUITETURA.md).

## Estrutura de alto nível

| Pasta | O que é | Observação |
|---|---|---|
| `libs/`, `products/` | as unidades da estrutura alvo (`davbr_*`) | criadas por `uv run dev new`; o codigo dos pacotes antigos foi para elas nas ondas 2 a 5 |
| `apps/` | composition roots (o que roda e deploya) | único lugar que importa tudo; isento do import-linter |
| `apps/field-automation/field-sync-job/` | o job do campo (pacote `field_sync_job`): `settings.py` (o único que lê ambiente), `wiring/` (uma fábrica por assunto: motor, OneLake, ArcGIS, persistência, logs, artefatos, documentos, e-mail, perfil; `providers.py` é a porta de entrada), `commands/` (diagnóstico, observabilidade, `setup_lakehouse` e as cascas do `check-workflow`), `maintenance/` (o painel de manutenção: as telas, que só desenham e chamam, e o `current_user`), `cli.py`, `main.py` e `notebooks/` | desde a SPEC-RM-50; a lógica do `workflow_check` mora no produto (`workflows/validation`, `blank_templates`, `preview`) e o app só reexporta; desde a SPEC-RM-52 o `wiring/maintenance.py` monta a tabela de janelas, o diário, a agenda, o arquivo de workflow, o painel e a rota do vigia (sempre AWS), e os notebooks de manutenção só importam e chamam |
| `tooling/` | `uv run dev`: `check`, `gen`, `affected`, `test`, `new`, `version`, `bump`, `build`, `release` | os atalhos antigos (`tools/dev.py`, `tools/new_branch.py`) sairam na SPEC-RM-60 |
| `unit.yaml` (em cada unidade) | manifesto: tipo, dono, ciclo de vida e dependências | fonte do `.importlinter`, do CODEOWNERS e do grafo de afetados |
| `.importlinter`, `.github/CODEOWNERS` | fronteiras e donos | **gerados** por `uv run dev gen` — não editar à mão |
| `pyproject.toml` (raiz) | workspace `uv` (membros = o app, `libs/**`, `products/*`, `tooling`) | raiz não é pacote publicável |
| `.releases/<app>.json` | BOM do último release de cada app: unidade, versão, wheel e sha256 do fecho | versionado no git; o `release.yml` exige que o build da `main` o reproduza |
| `deploy/fabric/` | instalador do notebook (`bom_install.py`), publicação no Built-in (`publish.py`), terceiros por app e validação pré-deploy | ver o README de lá; publicar no Built-in ainda é manual (não há API documentada) |
| `.github/workflows/release.yml` | tag `<app>@<versão>`, GitHub Release, homologação e produção | dispara quando um `.releases/*.json` entra na `main` |
| `libs/platform/` | `davbr_platform` (`pilot`): `configuration` (o parser de ambiente único e o `.env`), `observability` (logging, contexto de log, captura da rodada, perfil de ports), `http` (retentativa sem credencial no log, debug, TLS do SO) e `time.utc_now` | primeira lib com código de verdade (SPEC-RM-10); é a única de `libs/` que lê `os.environ` |
| `libs/capabilities/document-rendering/` | `davbr_document_rendering` (`pilot`): o motor de PDF — `ReportPdfAdapter.render(layout, RenderData)` devolve bytes, entrada neutra (`RenderData`, `AttachmentRef`, `LabelResolver`), secoes com `(section, ctx)`, layout, lint e schema | gravar o PDF com o nome de sempre é do `ReportFileExport` do `davbrautomation_field` (C10); o `davbrdocuments` ficou vazio até a SPEC-RM-60 |
| `libs/capabilities/templating/` | `davbr_templating` (`pilot`): tokens (`{camada.campo}`, `${CHAVE}`, `{AAAAMM}`) com uma grafia por consumidor, e data em template | usado pelo caminho de arquivo, pelo PDF e pelo e-mail; só stdlib (SPEC-RM-20) |
| `libs/capabilities/tabular-export/` | `davbr_tabular_export` (`pilot`): codec CSV e `ExcelExporter`, sempre em bytes | gravar o Excel no storage, com o nome de sempre, é do app (`field_sync_job/excel_storage.py`, C09) até a SPEC-RM-40 |
| `libs/integrations/arcgis/` | `davbr_arcgis` (`pilot`): modelos e atributos do ArcGIS, `auth` (`generate_token`), `change_tracking` (polling e `extractChanges`), `feature_layers` (consulta, edição, descoberta e metadado de serviço), `attachments`, `survey123` (conteúdo em bytes) e `choice_lists` | o `davbrgis` ficou só com o `LocalCsvUpdateAdapter` (vai para o produto na SPEC-RM-40) e o `davbrarcgis` só com o `state` |
| `libs/integrations/notifications/` | `davbr_notifications` (`pilot`): o contrato `EmailSenderPort`, o `EmailSendResult` e os canais SES, Power Automate e failover | o texto da assinatura mora no app (`field_sync_job/email_signature.py`, C07); o `davbrnotifications` ficou vazio até a SPEC-RM-60 |
| `libs/integrations/fabric/` | `davbr_fabric` (`pilot`): `runtime` ("estou no Fabric?", `RuntimeConfig`, SparkSession, credencial do OneLake), `secrets` (`SecretProvider` e a fábrica que recebe o mapa de cofres do app), `onelake` (filesystem) e `delta` (conflito de escrita, criação de tabela, Arrow do delta-rs) | não conhece tabela, cofre nem lakehouse (C06); os adapters de tabela seguem em `davbrfabric` até as SPEC-RM-30 a 40 |
| `libs/web/erm-design-system/` | `@davbr/erm-design-system`: CSS, logos e os 182 ícones da marca ERM | unidade TypeScript (`prototype`); ver o README dela, que compara com o ESG-Rating |
| `libs/domains/workflow-execution/` | `davbr_workflow_execution` (`pilot`): o motor de execucao — lease com fencing e heartbeat, logs (workflow, etapa, linha), dispatcher, registro de handlers por `str`, agregador com `ResultContributor`, etapa `run_cycle`; adapters spark, delta-rs, sqlite, sql e memoria com `namespace` (regra em `davbr_platform.naming`) | o `TimerWorkflowsOrchestrator` do campo e fachada do `WorkflowRunner`: carrega os workflows e formata o retorno |
| `libs/domains/incremental-processing/` | `davbr_incremental_processing` (`pilot`): o checkpoint generico (`Checkpoint`) com CAS e fencing, a porta `CheckpointStorePort`, chave injetada (`CheckpointKeyCodec`) e mapa de colunas (`ColumnMap`); adapters sqlite, delta-rs, spark, azure_sql e memoria com `namespace`, mais o cache de `list_checkpoints` | o campo fala `UpdateCheckpoint` pela ponte `UpdateCheckpointStore` (`davbrautomation_field`), e o app passa o `LegacyCheckpointKeyCodec` e os mapas legados: a tabela `update_checkpoints` nao muda (SPEC-RM-31) |
| `libs/domains/artifact-lifecycle/` | `davbr_artifact_lifecycle` (`pilot`): o arquivo gerado — `GeneratedFile` e o rastreio (`GeneratedFileLogPort`; adapters spark, delta-rs, memoria e o cache de uma operacao, com layout de colunas e `namespace`), `versioning` (`_vN` e hash), `ArtifactStorePort` (disco e memoria) e `naming/path_template` | o campo fala `GeneratedFileLog` pela ponte `GeneratedFileLogStore` e o app passa o layout legado: a tabela `generated_files` nao muda; o `ReportFileExport` grava o PDF pelo store; o indice `camada.campo` dos tokens fica no produto (SPEC-RM-32) |
| `products/field-automation/` | `davbr_field_automation`: o produto de campo inteiro — `domain/` (mudancas, configuracao, mapeamento, estado de checkpoint e polling, indice de valores), `ports/`, `application/` (`maintenance`, `sync_changes`, `build_outputs`, `commit_outputs`), `workflows/` (config, registro, schema), `adapters/` (ArcGIS, OneLake, disco, Spark, polling, documentos e as pontes sobre os motores) e `pipeline.py` | montado pelo app em `providers.py`; contratos de camadas e de etapas (R10) no `.importlinter`; desde a SPEC-RM-41 os orquestradores (`TimerUpdateCheckOrchestrator`, `SurveyMappingOrchestrator`, `TimerWorkflowExecutor`) sao fachadas sobre mixins de uma responsabilidade; exemplos saneados de workflow em `products/field-automation/workflows/examples`; desde a SPEC-RM-52 a manutenção de surveys (janelas, ligar e desligar, prévia e avanço de checkpoint com CAS, reprocessamento sem e-mail, vigia) mora em `domain/maintenance` e `application/maintenance`, etapa acima de `sync_changes` |
| `tooling/templates/` | os modelos do `dev new`: `python-lib`, `fabric-job`, `fastapi-api` e `react-web` | o `react-web` é um site que roda de verdade e entra no `pnpm -r build` |
| `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` | workspace Node: só `libs/web/*`, o template `react-web` e os sites em `apps/*/*` | pnpm 9 (versão no `packageManager`); Node 20 ou superior |
| `docs/kb/` | esta base de conhecimento destilada | leia primeiro |

## Regras de fronteira

Quem pode importar quem é **travado por `import-linter`** (não é convenção verbal), gerado dos
`unit.yaml` por `uv run dev gen`. Resumo: cada unidade só importa o que declara em `depends_on`; o
manifesto aplica a regra D1 (integração não depende de domínio, capacidade não depende de domínio,
produto não depende de produto); domínio e produto só importam integração na camada `adapters/`; só
o `app` importa tudo. A exceção de transição para os pacotes antigos (`deprecated`) saiu com eles na
SPEC-RM-60: a D1 vale inteira.
Gate: `uv run dev check`.

Detalhe completo, com diagrama de quem importa quem: [../ARQUITETURA.md](../ARQUITETURA.md) §3–4.

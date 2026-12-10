# `davbr_field_automation`

Produto de automação de campo: detecta mudanças nos surveys do Survey123, monta as saídas de cada
workflow (PDF, Excel, CSV de volta, e-mail) e as entrega, com checkpoint, lease e rastreio.

- **Tipo:** product · **Ciclo de vida:** pilot · **Manifesto:** [unit.yaml](unit.yaml)
- **Depende de:** `workflow-execution`, `incremental-processing`, `artifact-lifecycle`,
  `document-rendering`, `tabular-export`, `templating`, `arcgis`, `notifications`, `platform`,
  `fabric` (só nos adapters)

Veio dos pacotes antigos na SPEC-RM-40 (`davbrautomation_field`, `davbrautomation_core`,
`davbrarcgis`, `davbrgis`, `davbrfabric`, `davbrpersistence`), que ficaram vazios.

## Para quem vai mexer

- [AGENTS.md](AGENTS.md): onde mexer, o que não pode, como testar sem serviço real.
- [docs/estado-atual.md](docs/estado-atual.md): o que roda hoje e o que está em aberto.
- [docs/validacao-e-substituicao.md](docs/validacao-e-substituicao.md): testar a versão nova (com e sem
  autenticação, em homologação) e trocar o job em produção.
- [docs/kb/](docs/kb/README.md): a base de conhecimento do produto (a da plataforma é
  [docs/kb/ da raiz](../../docs/kb/README.md)).
- [docs/legado/](docs/legado/README.md): a documentação do campo de antes da absorção (histórico).

## O que faz

```python
from davbr_field_automation import CampoPipeline, CampoPipelineConfig

result = CampoPipeline(CampoPipelineConfig(workflow_id="wf-1", dry_run=True)).run(providers=providers)
```

`providers` é o que o app monta (`apps/field-automation/field-sync-job/src/field_sync_job/providers.py`): as portas
do produto satisfeitas por adapters concretos.

| Pasta | O que tem |
|---|---|
| `domain/` | `change_tracking/` (ChangeSet e mudanças), `configuration/` (`SurveyConfig`, `SurveyMappingConfig`), `mapping/` (`MappingEngine`, recebe a configuração pronta), `sync_changes/` (`UpdateCheckpoint`, chave de checkpoint, `PollingCheckpoint`, `PolledChange`, notificação do webhook, extrator de survey), `build_outputs/` (`GeneratedFileLog`, índice `camada.campo -> valor`), `maintenance/` (workflow e survey do inventário, janela, contatos, a troca textual de `enabled`, a decisão do vigia; sem relógio e sem I/O) |
| `ports/` | as portas do produto: polling, consulta, anexos, storage, CSV, Excel, relatório, configuração, checkpoint e rastreio; e as da manutenção: tabela de janelas, diário (só acrescenta e lê), agenda e arquivo de workflow |
| `application/` | as três etapas — `sync_changes/` (timer, webhook, ETL), `build_outputs/` (montagem, e-mail, reprocessamento), `commit_outputs/` (CSV de volta, lookup) —, a `maintenance/` (SPEC-RM-52, abaixo), e `commands/`, `handlers/`, `configuration/`. Os orquestradores são fachadas sobre um módulo por responsabilidade (SPEC-RM-41, abaixo) |
| `workflows/` | `WorkflowConfig`, o registro e o carregador dos `workflow_*.json`, montagem do `SurveyMappingConfig`, o registro dos handlers do campo no motor (`registration.py`), o schema do workflow (`workflows/schemas`) e, desde a SPEC-RM-50 (C21), o que o `check-workflow` do app usa: `validation/` (schema composto, lint, resumo, dados de exemplo, cópias de e-mail), `blank_templates` e `blank_template_config` (template em branco) e `preview` (o PDF de exemplo). Os exemplos saneados ficam fora do pacote, em `products/field-automation/workflows/examples` |
| `adapters/` | `arcgis/` (CSV do Survey123, anexos e rótulos do relatório), `onelake/`, `filesystem/`, `spark/`, `polling_state/`, `documents/` (gravação do PDF e do Excel), `incremental_processing/` e `artifact_lifecycle/` (as pontes sobre os motores), `maintenance/` (a tabela de janelas em delta-rs e em memória), `checkpoint_key_codec.py` |
| `pipeline.py` | `CampoPipeline`: a rodada do job, sobre o que o app injeta |

**Camadas.** O `.importlinter` trava `adapters -> application -> ports -> domain`. `domain/` não
importa integração nem lê relógio ou disco. `application/` e `ports/` importam só os módulos puros
das integrações (`davbr_arcgis.models`, `.attributes`, `.ports`; `davbr_notifications.models`,
`.ports`), e as etapas de `application/` ficam em camadas próprias (R10), de cima para baixo:
`maintenance`, `sync_changes`, `build_outputs` (usa o CSV de volta) e `commit_outputs`. Uma etapa não importa a de cima.

**Manutenção de surveys (SPEC-RM-52).** O que o painel de manutenção e o vigia fazem: declarar e
fechar janela, desligar e religar os `workflow_*.json` (janela antes do arquivo; religar só fecha
se todos voltarem), a prévia de três níveis, o avanço de checkpoint com CAS e o laço, o
reprocessamento sem e-mail (por estrutura: a config só tem a saída `report_export`), a conferência
em `generated_files`, o e-mail perdido e o vigia. Os casos de uso recebem um `MaintenanceContext`
com as portas pelo nome; o app monta (`field_sync_job.wiring.maintenance`) e as telas do app só
desenham e chamam. Fica acima de `sync_changes` porque usa o reprocessamento e lê checkpoint, e
nada do job a importa. A tabela de janelas tem os dois motores da ADR 016
(`adapters/maintenance/delta_rs.py` e `spark.py`, com a mesma linha em `rows.py`); painel e vigia
seguem o `FABRIC_ENGINE` do job, e rodam em notebook Spark (Runtime 2.0) enquanto o notebook Python
do Fabric não tiver kernel 3.13.

**Pontes.** O checkpoint e o rastreio são gravados pelos motores genéricos
(`davbr_incremental_processing`, `davbr_artifact_lifecycle`). O produto fala `UpdateCheckpoint` e
`GeneratedFileLog`, e as pontes de `adapters/` convertem na borda. O app passa a chave legada
(`LegacyCheckpointKeyCodec`) e os layouts de coluna legados, então as tabelas de produção não mudam.

## API pública

O que está em `__all__` de `davbr_field_automation`: `CampoPipeline`, `CampoPipelineConfig`,
`CampoPipelineResult` e as três etapas (`sync_changes`, `build_outputs`, `commit_outputs`). O teste
`tests/test_davbr_field_automation_public_api.py` trava a lista: mudar a API pública exige mudar o
teste no mesmo PR.

## O que NÃO faz

- **Não monta os adapters.** Quem escolhe Spark, delta-rs, SQLite ou disco, e lê o ambiente, é o app.
- **Não renderiza PDF nem monta Excel.** São do `davbr_document_rendering` e do
  `davbr_tabular_export`; aqui ficam a escolha de pasta e nome e a gravação.
- **Não guarda configuração de cliente.** Os workflows de produção vêm do OneLake (`WORKFLOWS_DIR`);
  no repositório ficam só o schema e exemplos (decisão 014).
- **Não guarda lógica nas fachadas.** Desde a SPEC-RM-41, `TimerUpdateCheckOrchestrator`,
  `SurveyMappingOrchestrator` e `TimerWorkflowExecutor` mantêm a API de sempre sobre mixins e
  módulos de uma responsabilidade (sonda, varredura, checkpoint, registro raiz, replay, montagem,
  relatório, e-mail, rastreio, gravação, CSV de volta, handler, mapper). Duas exceções ao teto de
  600 linhas: `timer_update_check_orchestrator` (o `_check_and_sync`, cerca de 450 linhas, é a
  sequência da rodada) e `email_delivery_service` (603).

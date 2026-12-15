# `davbr_field_automation`

Producto de automatización de campo: detecta cambios en los surveys de Survey123, prepara las salidas
de cada workflow (PDF, Excel, CSV de vuelta y correo) y las entrega, con checkpoint, lease y rastreo.

- **Tipo:** product · **Ciclo de vida:** pilot · **Manifiesto:** [unit.yaml](unit.yaml)
- **Depende de:** `workflow-execution`, `incremental-processing`, `artifact-lifecycle`,
  `document-rendering`, `tabular-export`, `templating`, `arcgis`, `notifications`, `platform`,
  `fabric` (solo en los adapters)

Provino de los paquetes antiguos en la SPEC-RM-40 (`davbrautomation_field`, `davbrautomation_core`,
`davbrarcgis`, `davbrgis`, `davbrfabric`, `davbrpersistence`), que quedaron vacíos.

## Para quien vaya a trabajar en él

- [AGENTS.md](AGENTS.md): dónde modificar, qué no se puede hacer y cómo probar sin un servicio real.
- [docs/estado-atual.md](docs/estado-atual.md): lo que funciona hoy y lo que está pendiente.
- [docs/validacao-e-substituicao.md](docs/validacao-e-substituicao.md): probar la nueva versión (con y sin
  autenticación, en homologación) y cambiar el job en producción.
- [docs/kb/](docs/kb/README.md): la base de conocimiento del producto (la de la plataforma está en
  [docs/kb/ de la raíz](../../docs/kb/README.md)).
- [docs/legado/](docs/legado/README.md): la documentación de campo anterior a la absorción (histórica).

## Qué hace

```python
from davbr_field_automation import CampoPipeline, CampoPipelineConfig

result = CampoPipeline(CampoPipelineConfig(workflow_id="wf-1", dry_run=True)).run(providers=providers)
```

`providers` es lo que la app construye (`apps/field-automation/field-sync-job/src/field_sync_job/providers.py`):
los puertos del producto satisfechos por adapters concretos.

| Carpeta | Contenido |
|---|---|
| `domain/` | `change_tracking/` (ChangeSet y cambios), `configuration/` (`SurveyConfig`, `SurveyMappingConfig`), `mapping/` (`MappingEngine`, recibe la configuración preparada), `sync_changes/` (`UpdateCheckpoint`, clave de checkpoint, `PollingCheckpoint`, `PolledChange`, notificación del webhook, extractor de survey), `build_outputs/` (`GeneratedFileLog`, índice `camada.campo -> valor`), `maintenance/` (workflow y survey del inventario, ventana, contactos, cambio textual de `enabled`, decisión del vigilante; sin reloj ni I/O) |
| `ports/` | los puertos del producto: polling, consulta, adjuntos, storage, CSV, Excel, informe, configuración, checkpoint y rastreo; y los de mantenimiento: tabla de ventanas, diario (solo añade y lee), agenda y archivo de workflow |
| `application/` | las tres etapas — `sync_changes/` (timer, webhook, ETL), `build_outputs/` (preparación, correo, reprocesamiento), `commit_outputs/` (CSV de vuelta, lookup) —, `maintenance/` (SPEC-RM-52, abajo), y `commands/`, `handlers/`, `configuration/`. Los orquestadores son fachadas sobre un módulo por responsabilidad (SPEC-RM-41, abajo) |
| `workflows/` | `WorkflowConfig`, el registro y cargador de los `workflow_*.json`, preparación de `SurveyMappingConfig`, el registro de los handlers de campo en el motor (`registration.py`), el schema del workflow (`workflows/schemas`) y, desde la SPEC-RM-50 (C21), lo que usa `check-workflow` de la app: `validation/` (schema compuesto, lint, resumen, datos de ejemplo, copias de correo), `blank_templates` y `blank_template_config` (plantilla en blanco) y `preview` (PDF de ejemplo). Los ejemplos saneados están fuera del paquete, en `products/field-automation/workflows/examples` |
| `adapters/` | `arcgis/` (CSV de Survey123, adjuntos y etiquetas del informe), `onelake/`, `filesystem/`, `spark/`, `polling_state/`, `documents/` (escritura del PDF y del Excel), `incremental_processing/` y `artifact_lifecycle/` (puentes sobre los motores), `maintenance/` (tabla de ventanas en delta-rs y en memoria), `checkpoint_key_codec.py` |
| `pipeline.py` | `CampoPipeline`: la ejecución del job, sobre lo que inyecta la app |

**Capas.** `.importlinter` impone `adapters -> application -> ports -> domain`. `domain/` no importa
integraciones ni lee el reloj o el disco. `application/` y `ports/` solo importan los módulos puros
de las integraciones (`davbr_arcgis.models`, `.attributes`, `.ports`; `davbr_notifications.models`,
`.ports`), y las etapas de `application/` están en capas propias (R10), de arriba hacia abajo:
`maintenance`, `sync_changes`, `build_outputs` (usa el CSV de vuelta) y `commit_outputs`. Una etapa
no importa la superior.

**Mantenimiento de surveys (SPEC-RM-52).** Lo que hacen el panel de mantenimiento y el vigilante:
declarar y cerrar una ventana, desactivar y volver a activar los `workflow_*.json` (ventana antes del
archivo; volver a activar solo cierra si todos regresan), la vista previa de tres niveles, el avance
de checkpoint con CAS y el bucle, el reprocesamiento sin correo (por estructura: la configuración
solo tiene la salida `report_export`), la comprobación en `generated_files`, el correo perdido y el
vigilante. Los casos de uso reciben un `MaintenanceContext` con los puertos por nombre; la app lo
construye (`field_sync_job.wiring.maintenance`) y sus pantallas solo dibujan y llaman. Está por encima
de `sync_changes` porque usa el reprocesamiento y lee checkpoint, y nada del job lo importa. La tabla
de ventanas tiene los dos motores de la ADR 016 (`adapters/maintenance/delta_rs.py` y `spark.py`, con
la misma fila en `rows.py`); el panel y el vigilante siguen el `FABRIC_ENGINE` del job y se ejecutan
en un notebook Spark (Runtime 2.0) mientras el notebook Python de Fabric no tenga kernel 3.13.

**Puentes.** Los motores genéricos (`davbr_incremental_processing`, `davbr_artifact_lifecycle`)
guardan el checkpoint y el rastreo. El producto habla `UpdateCheckpoint` y `GeneratedFileLog`, y
los puentes de `adapters/` convierten en el límite. La app pasa la clave heredada
(`LegacyCheckpointKeyCodec`) y los diseños de columnas heredados, por lo que las tablas de producción
no cambian.

## API pública

Lo que está en `__all__` de `davbr_field_automation`: `CampoPipeline`, `CampoPipelineConfig`,
`CampoPipelineResult` y las tres etapas (`sync_changes`, `build_outputs`, `commit_outputs`). La prueba
`tests/test_davbr_field_automation_public_api.py` protege la lista: cambiar la API pública exige cambiar
la prueba en el mismo PR.

## Qué NO hace

- **No construye los adapters.** La app elige Spark, delta-rs, SQLite o disco y lee el entorno.
- **No renderiza PDF ni prepara Excel.** Corresponden a `davbr_document_rendering` y
  `davbr_tabular_export`; aquí se eligen la carpeta y el nombre, y se guardan.
- **No guarda configuración de clientes.** Los workflows de producción vienen de OneLake (`WORKFLOWS_DIR`);
  en el repositorio solo están el schema y ejemplos (decisión 014).
- **No guarda lógica en las fachadas.** Desde la SPEC-RM-41, `TimerUpdateCheckOrchestrator`,
  `SurveyMappingOrchestrator` y `TimerWorkflowExecutor` mantienen la API de siempre sobre mixins y
  módulos de una responsabilidad (sondeo, recorrido, checkpoint, registro raíz, replay, preparación,
  informe, correo, rastreo, escritura, CSV de vuelta, handler, mapper). Dos excepciones al límite de
  600 líneas: `timer_update_check_orchestrator` (`_check_and_sync`, unas 450 líneas, es la secuencia
  de la ejecución) y `email_delivery_service` (603).

---
tags: [mapa, arquitetura]
status: ativo
escopo: plataforma
resumo: Dónde está cada cosa en el monorepositorio y quién puede importar a quién
cobre: []
---

# Mapa del código

> Objetivo: que alguien (o la IA) encuentre el módulo correcto sin recorrer todo el repositorio.
> `cobre: []` es intencional: esto es un mapa, no deriva de una sola ruta de código.
> Detalles de taxonomía y límites: [../ARQUITETURA.md](../ARQUITETURA.md).

## Estructura de alto nivel

| Carpeta | Qué es | Observación |
|---|---|---|
| `libs/`, `products/` | las unidades de la estructura objetivo (`davbr_*`) | creadas por `uv run dev new`; el código de los paquetes antiguos pasó a ellas en las oleadas 2 a 5 |
| `apps/` | composition roots (lo que se ejecuta y despliega) | único lugar que importa todo; exento de import-linter |
| `apps/field-automation/field-sync-job/` | el job de campo (paquete `field_sync_job`): `settings.py` (el único que lee el entorno), `wiring/` (una fábrica por tema: motor, OneLake, ArcGIS, persistencia, logs, artefactos, documentos, correo, perfil; `providers.py` es el punto de entrada), `commands/` (diagnóstico, observabilidad, `setup_lakehouse` y los envoltorios de `check-workflow`), `maintenance/` (el panel de mantenimiento: las pantallas, que solo dibujan y llaman, y `current_user`), `cli.py`, `main.py` y `notebooks/` | desde la SPEC-RM-50; la lógica de `workflow_check` vive en el producto (`workflows/validation`, `blank_templates`, `preview`) y la app solo la reexporta; desde la SPEC-RM-52 `wiring/maintenance.py` construye la tabla de ventanas, el diario, la agenda, el archivo de workflow, el panel y la ruta del vigilante (siempre AWS), y los notebooks de mantenimiento solo importan y llaman |
| `tooling/` | `uv run dev`: `check`, `gen`, `affected`, `test`, `new`, `version`, `bump`, `build`, `release` | los accesos antiguos (`tools/dev.py`, `tools/new_branch.py`) se retiraron en la SPEC-RM-60 |
| `unit.yaml` (en cada unidad) | manifiesto: tipo, responsable, ciclo de vida y dependencias | fuente de `.importlinter`, CODEOWNERS y el grafo de afectados |
| `.importlinter`, `.github/CODEOWNERS` | límites y responsables | **generados** por `uv run dev gen`: no editar a mano |
| `pyproject.toml` (raíz) | workspace `uv` (miembros = la app, `libs/**`, `products/*`, `tooling`) | la raíz no es un paquete publicable |
| `.releases/<app>.json` | BOM del último release de cada app: unidad, versión, wheel y sha256 del conjunto de dependencias | versionado en git; `release.yml` exige que el build de `main` lo reproduzca |
| `deploy/fabric/` | instalador del notebook (`bom_install.py`), publicación en Built-in (`publish.py`), terceros por app y validación previa al despliegue | véase su README; publicar en Built-in sigue siendo manual (no hay API documentada) |
| `.github/workflows/release.yml` | etiqueta `<app>@<versão>`, GitHub Release, homologación y producción | se dispara cuando un `.releases/*.json` entra en `main` |
| `libs/platform/` | `davbr_platform` (`pilot`): `configuration` (el único parser del entorno y `.env`), `observability` (logging, contexto de log, captura de la ejecución, perfil de ports), `http` (reintento sin credenciales en el log, debug, TLS del SO) y `time.utc_now` | primera librería con código real (SPEC-RM-10); es la única de `libs/` que lee `os.environ` |
| `libs/capabilities/document-rendering/` | `davbr_document_rendering` (`pilot`): el motor de PDF — `ReportPdfAdapter.render(layout, RenderData)` devuelve bytes, entrada neutra (`RenderData`, `AttachmentRef`, `LabelResolver`), secciones con `(section, ctx)`, diseño, lint y schema | guardar el PDF con el nombre de siempre corresponde a `ReportFileExport` de `davbrautomation_field` (C10); `davbrdocuments` quedó vacío hasta la SPEC-RM-60 |
| `libs/capabilities/templating/` | `davbr_templating` (`pilot`): tokens (`{camada.campo}`, `${CHAVE}`, `{AAAAMM}`) con una sintaxis por consumidor, y fecha en la plantilla | usado por la ruta del archivo, por el PDF y por el correo; solo stdlib (SPEC-RM-20) |
| `libs/capabilities/tabular-export/` | `davbr_tabular_export` (`pilot`): codec CSV y `ExcelExporter`, siempre en bytes | guardar el Excel en storage, con el nombre de siempre, corresponde a la app (`field_sync_job/excel_storage.py`, C09) hasta la SPEC-RM-40 |
| `libs/integrations/arcgis/` | `davbr_arcgis` (`pilot`): modelos y atributos de ArcGIS, `auth` (`generate_token`), `change_tracking` (polling y `extractChanges`), `feature_layers` (consulta, edición, descubrimiento y metadatos de servicio), `attachments`, `survey123` (contenido en bytes) y `choice_lists` | `davbrgis` quedó solo con `LocalCsvUpdateAdapter` (pasa al producto en la SPEC-RM-40) y `davbrarcgis` solo con `state` |
| `libs/integrations/notifications/` | `davbr_notifications` (`pilot`): el contrato `EmailSenderPort`, `EmailSendResult` y los canales SES, Power Automate y failover | el texto de la firma vive en la app (`field_sync_job/email_signature.py`, C07); `davbrnotifications` quedó vacío hasta la SPEC-RM-60 |
| `libs/integrations/fabric/` | `davbr_fabric` (`pilot`): `runtime` («¿estoy en Fabric?», `RuntimeConfig`, SparkSession, credencial de OneLake), `secrets` (`SecretProvider` y la fábrica que recibe el mapa de almacenes de secretos de la app), `onelake` (filesystem) y `delta` (conflicto de escritura, creación de tabla, Arrow de delta-rs) | no conoce ninguna tabla, almacén de secretos ni lakehouse (C06); los adapters de tabla siguen en `davbrfabric` hasta las SPEC-RM-30 a 40 |
| `libs/web/erm-design-system/` | `@davbr/erm-design-system`: CSS, logos y los 182 iconos de la marca ERM | unidad TypeScript (`prototype`); véase su README, que compara con ESG-Rating |
| `libs/domains/workflow-execution/` | `davbr_workflow_execution` (`pilot`): el motor de ejecución — lease con fencing y heartbeat, logs (workflow, etapa, fila), dispatcher, registro de handlers por `str`, agregador con `ResultContributor`, etapa `run_cycle`; adapters spark, delta-rs, sqlite, sql y memoria con `namespace` (regla en `davbr_platform.naming`) | `TimerWorkflowsOrchestrator` de campo es una fachada de `WorkflowRunner`: carga los workflows y formatea la respuesta |
| `libs/domains/incremental-processing/` | `davbr_incremental_processing` (`pilot`): el checkpoint genérico (`Checkpoint`) con CAS y fencing, el puerto `CheckpointStorePort`, clave inyectada (`CheckpointKeyCodec`) y mapa de columnas (`ColumnMap`); adapters sqlite, delta-rs, spark, azure_sql y memoria con `namespace`, además de la caché de `list_checkpoints` | campo habla `UpdateCheckpoint` mediante el puente `UpdateCheckpointStore` (`davbrautomation_field`), y la app pasa `LegacyCheckpointKeyCodec` y los mapas heredados: la tabla `update_checkpoints` no cambia (SPEC-RM-31) |
| `libs/domains/artifact-lifecycle/` | `davbr_artifact_lifecycle` (`pilot`): el archivo generado — `GeneratedFile` y el rastreo (`GeneratedFileLogPort`; adapters spark, delta-rs, memoria y la caché de una operación, con diseño de columnas y `namespace`), `versioning` (`_vN` y hash), `ArtifactStorePort` (disco y memoria) y `naming/path_template` | campo habla `GeneratedFileLog` mediante el puente `GeneratedFileLogStore` y la app pasa el diseño heredado: la tabla `generated_files` no cambia; `ReportFileExport` guarda el PDF mediante el store; el índice `camada.campo` de los tokens queda en el producto (SPEC-RM-32) |
| `products/field-automation/` | `davbr_field_automation`: todo el producto de campo — `domain/` (cambios, configuración, mapeo, estado de checkpoint y polling, índice de valores), `ports/`, `application/` (`maintenance`, `sync_changes`, `build_outputs`, `commit_outputs`), `workflows/` (configuración, registro, schema), `adapters/` (ArcGIS, OneLake, disco, Spark, polling, documentos y los puentes sobre los motores) y `pipeline.py` | construido por la app en `providers.py`; contratos de capas y etapas (R10) en `.importlinter`; desde la SPEC-RM-41 los orquestadores (`TimerUpdateCheckOrchestrator`, `SurveyMappingOrchestrator`, `TimerWorkflowExecutor`) son fachadas sobre mixins de una responsabilidad; ejemplos de workflow saneados en `products/field-automation/workflows/examples`; desde la SPEC-RM-52 el mantenimiento de surveys (ventanas, activar y desactivar, vista previa y avance de checkpoint con CAS, reprocesamiento sin correo, vigilante) vive en `domain/maintenance` y `application/maintenance`, etapa por encima de `sync_changes` |
| `tooling/templates/` | las plantillas de `dev new`: `python-lib`, `fabric-job`, `fastapi-api` y `react-web` | `react-web` es un sitio que funciona de verdad y entra en `pnpm -r build` |
| `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` | workspace Node: solo `libs/web/*`, la plantilla `react-web` y los sitios en `apps/*/*` | pnpm 9 (versión en `packageManager`); Node 20 o superior |
| `docs/kb/` | esta base de conocimiento destilada | leer primero |

## Reglas de límites

Quién puede importar a quién está **impuesto por `import-linter`** (no es una convención verbal),
generado a partir de los `unit.yaml` por `uv run dev gen`. En resumen: cada unidad solo importa lo
que declara en `depends_on`; el manifiesto aplica la regla D1 (integration no depende de domain,
capability no depende de domain, product no depende de product); domain y product solo importan
integration en la capa `adapters/`; solo la `app` importa todo. La excepción de transición para los
paquetes antiguos (`deprecated`) desapareció con ellos en la SPEC-RM-60: D1 se aplica íntegramente.
Gate: `uv run dev check`.

Todos los detalles, con diagrama de quién importa a quién: [../ARQUITETURA.md](../ARQUITETURA.md) §3–4.

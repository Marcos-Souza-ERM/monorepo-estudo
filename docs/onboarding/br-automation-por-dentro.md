# Guía visual del monorepositorio (versión Markdown)

> Conversión de la guía visual interactiva. Se convirtió el texto estático; se omitieron los filtros, la exploración mediante clics y el contenido insertado por JavaScript.
> Fuente original: `docs/onboarding/br-automation-por-dentro.html`.

Br-Automation por dentro

Plataforma de automatización · ERM Brasil · noviembre de 2026

# Br-Automation por dentro

Cómo está organizado el monorepositorio después de la refactorización, qué reglas exige, cómo contribuir sin romper nada, en qué punto está el proyecto y dónde todavía se puede mejorar. Preparado para quienes trabajarán en el código a partir de ahora.

**13** unidades: 1 app, 1 producto, 11 librerías

**4.191** pruebas en la suite cotidiana

**23** contratos de importación en CI

**RM-00 a RM-60** specs de la refactorización implementadas en el código

[El mapa](#mapa) [Las carpetas](#pastas) [Las unidades](#unidades) [Las reglas](#regras) [Una ejecución del job](#rodada) [Cómo contribuir](#contribuir) [Versión y entrega](#entrega) [Dónde estamos](#estado) [Oportunidades](#oportunidades) [Para leer después](#leitura)

1 · El mapa

## Tres lugares, y la dependencia solo desciende

Antes, el mismo comportamiento estaba repartido en 9 paquetes `davbr*` que mezclaban el motor genérico con el negocio de campo. Ahora cada carpeta tiene un solo papel y, cuanto más abajo, más genérica y estable es.

app `apps/<produto>/<app>/`

Lo que se ejecuta por sí solo: lee el entorno, elige los adapters, construye y ejecuta. Es el único que importa todo.
`field-sync-job`

depende de ↓

product `products/<produto>/`

Las reglas y el vocabulario de un producto. Un producto no importa otro.
`field-automation`

depende de ↓

domain `libs/domains/`

Regla de negocio genérica, con estado. Usa integraciones solo en la capa `adapters/`.
`workflow-execution` `incremental-processing` `artifact-lifecycle`

capability `libs/capabilities/`

Mecanismo técnico sin responsable de negocio.
`document-rendering` `tabular-export` `templating`

integration `libs/integrations/`

Cliente de UN sistema externo; no sabe qué es una regla de negocio.
`arcgis` `fabric` `notifications`

platform `libs/platform/`

Lo que usa cada app: configuración, log, http, reloj.
`platform`

**Fuera de las unidades:** `tooling/` (la CLI `uv run dev` y las plantillas de `dev new`), `deploy/fabric/` (BOM, instalador, publicación), `tests/` (arquitectura, paridad, despliegue), `scripts/` y `docs/`. También hay una unidad TypeScript, `libs/web/erm-design-system`, la identidad ERM para sitios.

2 · Las carpetas, a través del producto de campo

## Cada carpeta responde a una pregunta

La forma más rápida de entender la estructura es recorrerla con el producto que ya existe. Primero, qué hace el producto; después, cada carpeta, qué contiene y por qué; por último, una pieza real que atraviesa las carpetas y las preguntas para decidir dónde va tu código.

### El producto de campo en 30 segundos

Los técnicos rellenan fichas en **Survey123** (ArcGIS). Cada 5 minutos el job comprueba qué cambió en cada survey y, para cada **workflow** configurado, genera las salidas: el PDF del informe, el Excel, el CSV de vuelta a ArcGIS y el correo para el equipo o el cliente. Guarda hasta dónde ha leído (checkpoint), no se ejecuta dos veces simultáneamente (lease) y registra cada archivo generado (rastreo).

También existe el **mantenimiento de surveys**: un panel y un vigilante para cuando alguien modifica un survey en ArcGIS (desactivar el workflow, avanzar el checkpoint, reprocesar sin correo, volver a activarlo).

### Qué es un workflow y por qué esto es un producto

Un workflow es un archivo `workflow_*.json`: «cuando cambie el survey X, genera el informe Y y envíalo a Z». **Un informe nuevo es un JSON nuevo, no código nuevo.** Los workflows reales viven en OneLake, nunca en git.

Survey, layer, ficha, repeat y workflow de campo son vocabulario de un negocio. Por eso el código que habla ese idioma vive en `products/field-automation/`, y lo que serviría a cualquier automatización (checkpoint, lease, PDF, cliente de ArcGIS) bajó a `libs/`.

### Explora las carpetas

- apps/ app
- field-automation/field-sync-job/
- src/field_sync_job/
- wiring/
- maintenance/
- notebooks/
- products/field-automation/ producto
- src/davbr_field_automation/
- domain/
- ports/
- application/
- adapters/
- workflows/
- pipeline.py
- tests/
- workflows/
- docs/
- libs/ librerías
- domains/
- capabilities/
- integrations/
- platform/
- web/erm-design-system/
- tooling/ reglas
- deploy/fabric/ entrega
- .releases/ entrega
- tests/ repositorio
- docs/
- scripts/
- dev/pdf_generator/
- storage/
- fuera de git

### Una pieza que atraviesa las carpetas: el checkpoint

El checkpoint guarda hasta dónde ha leído el job cada layer de cada survey. Pasa por seis lugares y cada uno tiene un motivo para estar donde está.

- apps/field-automation/field-sync-job/src/field_sync_job/wiring/persistence.py **La app elige el motor.** `build_checkpoint_store` devuelve `DeltaCheckpointStore` en Fabric con `FABRIC_ENGINE=spark` (el predeterminado), `DeltaRsCheckpointStore` con `FABRIC_ENGINE=delta-rs` y `SQLite3CheckpointStore` en la máquina; `build_update_checkpoint` coloca encima la caché y el puente de campo. Por qué aquí: solo la app sabe en qué entorno está.
- products/…/application/sync_changes/checkpoint_policy.py **El caso de uso lee y escribe mediante el puerto.** Decide cuándo avanzar el checkpoint, sin saber si detrás hay Delta o SQLite. Por qué aquí: es la orquestación de un paso de la ejecución, en la etapa `sync_changes`.
- products/…/ports/update_checkpoint.py **El puerto, en el vocabulario de campo.** `UpdateCheckpointPort.get_checkpoint(survey_id, table_id, workflow_id)`. Por qué aquí: es lo que necesita el caso de uso; en las pruebas, un falso implementa el mismo puerto.
- products/…/domain/sync_changes/checkpoint_key.py **La regla pura: el formato de la clave.** `build_checkpoint_key` construye `wf_<workflow>_survey_<id>_layer_<n>`, única fuente de verdad de ese formato. Por qué aquí: es una regla de campo y se prueba solo con valores.
- products/…/adapters/incremental_processing/update_checkpoint_store.py **El puente entre campo y el motor genérico.** Convierte `UpdateCheckpoint` (survey, layer, último EditDate) en `Checkpoint` (source_id, stream_id, cursor) y viceversa, con la clave de `LegacyCheckpointKeyCodec`. Por qué aquí: es un adapter que conoce survey y layer, por lo que pertenece al producto, y mantiene la fila guardada igual a la de producción.
- libs/domains/incremental-processing/ **El motor genérico.** `Checkpoint`, `CheckpointStorePort` y un adapter por tecnología: `delta_rs/`, `spark/`, `sqlite/`, `azure_sql/`, `memory/`, con escritura condicional (CAS). Por qué aquí: «procesar solo lo que cambió desde la última vez» sirve para cualquier automatización; no sabe qué es un survey.

### ¿Dónde va mi código? Pregunta en este orden

¿Lee una variable de entorno, secreto o elige entre implementaciones? La app: settings.py, vaults.py, wiring/

¿Es una pantalla, comando de CLI o celda de notebook? La app: maintenance/, commands/, cli.py (el notebook solo llama)

¿Serviría a otro producto, sin vocabulario de campo en la API? libs/ (las cuatro preguntas de la ADR 008 deciden el tipo)

¿Toca el mundo: disco, Delta, ArcGIS, correo? products/…/adapters/

¿Coordina pasos usando puertos? products/…/application/<etapa>/ (y el puerto nuevo en ports/)

¿Se puede probar solo con valores, sin reloj ni I/O? products/…/domain/

3 · Las unidades

## Cada unidad tiene manifiesto, responsable y versión

Una unidad es una carpeta con `unit.yaml`: un paquete, pruebas propias, README y versión propia. El manifiesto declara el tipo y de quién puede depender; `.importlinter` y `CODEOWNERS` se generan a partir de él.

| Unidad | Tipo | Paquete | Versión | Líneas (src) | Archivos de prueba | Ciclo |
|---|---|---|---|---|---|---|
| `field-sync-job` | app | `field_sync_job` | 0.2.33 | 3.944 | 27 | production |
| `field-automation` | product | `davbr_field_automation` | 0.7.0 | 21.119 | 83 | pilot |
| `workflow-execution` | domain | `davbr_workflow_execution` | 0.4.0 | 5.032 | 22 | pilot |
| `incremental-processing` | domain | `davbr_incremental_processing` | 0.3.0 | 2.314 | 11 | pilot |
| `artifact-lifecycle` | domain | `davbr_artifact_lifecycle` | 0.3.0 | 1.457 | 11 | pilot |
| `document-rendering` | capability | `davbr_document_rendering` | 0.4.0 | 7.283 | 7 | pilot |
| `tabular-export` | capability | `davbr_tabular_export` | 0.2.0 | 274 | 3 | pilot |
| `templating` | capability | `davbr_templating` | 0.2.0 | 272 | 3 | pilot |
| `arcgis` | integration | `davbr_arcgis` | 0.2.0 | 3.110 | 11 | pilot |
| `fabric` | integration | `davbr_fabric` | 0.2.0 | 1.003 | 6 | pilot |
| `notifications` | integration | `davbr_notifications` | 0.3.0 | 1.102 | 5 | pilot |
| `platform` | platform | `davbr_platform` | 0.3.0 | 1.206 | 8 | pilot |

Versiones del 2026-11-12; líneas y pruebas medidas el 2026-11-05. La lista actual: `uv run dev version`. Producción todavía ejecuta la versión antigua (0.2.32, paquetes `davbr*`, notebook Python con delta-rs); la nueva está en homologación en Spark Runtime 2.0.

4 · Las reglas

## Supervisadas por herramientas, no por buena voluntad

`uv run dev check` ejecuta lo mismo en el hook de pre-push y en CI: valida el manifiesto, los archivos generados, los contratos de importación y mypy. Si falla, el PR no entra.

### Entre unidades (regla D1)

| La unidad es… | …puede depender de |
|---|---|
| `platform` | platform |
| `integration` | platform |
| `capability` | platform, capability |
| `domain` | platform, capability, integration (solo en `adapters/`) |
| `product` | platform, capability, integration, domain |
| `app` | todo, salvo otra app |

Y nunca: un producto importando otro; integration o capability importando domain; ciclos.

### Dentro de domain y product

**adapters/** habla con el mundo: Spark, delta-rs, SQLite, disco, ArcGIS, correo

**application/** los casos de uso: orquestan puertos, no saben de dónde vienen los datos

**ports/** los contratos (Protocol/ABC) que usa application

**domain/** la regla pura: sin reloj, sin I/O, sin integración

Una capa solo importa las inferiores. El reloj llega por parámetro: `domain/` recibe `now`, nunca llama a `datetime.now`.

### Las etapas del producto

`field-automation` divide `application/` en etapas, y una etapa no importa la superior: `maintenance` → `sync_changes` → `build_outputs` → `commit_outputs`. Buscar cambios en ArcGIS, preparar documento y correo, devolver CSV; el mantenimiento de surveys queda por encima de todas porque usa el reprocesamiento y lee checkpoint.

**¿Cuándo va un código a `libs/`?** Cuando responde «sí» a las cuatro preguntas de la ADR 008: la API no contiene vocabulario de producto; otro tipo de producto lo usaría; se puede probar por separado; tiene responsable. Cuidado con «es genérico, va a platform»: así nació el antiguo `davbrcore`.

5 · Una ejecución del job

## Cada 5 minutos, a través del código

Qué ocurre cuando la programación de Fabric dispara el notebook de producción.

- **El notebook solo instala y llama.** `jobs/field_sync_job.ipynb` (kernel PySpark, Spark Runtime 2.0) instala los wheels mediante el BOM con `pip_install` (comprobando el sha256), indica los almacenes de secretos de Key Vault y la carpeta de workflows, y llama a `field_sync_job.main.run()`.
- **La app construye.** `settings.py` es el único que lee el entorno; `wiring/` elige los adapters mediante `FABRIC_ENGINE` (Spark en Fabric, SQLite y disco en la máquina) y entrega los puertos al producto.
- **La sonda pregunta «¿hay trabajo?».** Antes de escribir lease y log, hace una consulta de solo lectura a ArcGIS. En el 96 % de las ejecuciones no hay cambios y el ciclo vacío bajó de 260 s a 25 s en el notebook Python (en Spark todavía está el tiempo de apertura de la sesión).
- **`sync_changes` busca los cambios** desde el checkpoint de cada layer (`davbr_arcgis` para la consulta, `davbr_incremental_processing` para el checkpoint con CAS).
- **`build_outputs` prepara las salidas:** el PDF mediante `davbr_document_rendering`, el Excel mediante `davbr_tabular_export`, el correo mediante `davbr_notifications` (AWS con respaldo en Power Automate) y el rastreo en `generated_files`.
- **El checkpoint avanza** y el ciclo deja la fila `run_cycle` en `flow_step_logs`, que es la señal de vida del programador.

6 · Cómo contribuir

## Trunk-based, PR pequeño, gate único

Cada trabajo comienza en una issue. La rama sale de `origin/main` y vuelve a `main` mediante PR con squash; ya no existen `develop` ni `testing`. CI solo se ejecuta en PR: para verlo antes de pedir revisión, abre el PR en draft. Para entrar se necesitan `CI OK` en verde y la aprobación de un responsable. El paso a paso completo, con cada barrera y cómo resolverla, está en `CONTRIBUTING.md`.

### El día a día

```text
 `uv sync --group dev --group test   # siempre con los grupos
pre-commit install                 # una vez: activa los hooks
pre-commit install --hook-type pre-push
uv run dev check                   # manifiesto, contratos, mypy
uv run dev affected                # lo que afecta la rama
uv run dev test --affected         # las pruebas correspondientes
uv run dev test -q -m "not real_api and not azure_sql"
uv run pytest -m paridade          # el job sigue igual`
```

### Crear una unidad

```text
 `uv run dev new capability pdf-x \
  --depends-on platform --dry-run
uv run dev new app campo/api \
  --runtime fastapi-api
uv run dev gen                     # .importlinter, CODEOWNERS`
```

Plantillas: `python-lib`, `fabric-job`, `fastapi-api`, `react-web`. Nace con el nombre definitivo `davbr_<nome>`.

| Quiero… | Va en… |
|---|---|
| cambiar una regla de campo | `products/field-automation/src/.../domain/` (regla pura) o `application/<etapa>/` (caso de uso) |
| hablar con un sistema nuevo | un cliente en `libs/integrations/` y el adapter en `adapters/` de quien lo usa |
| algo que otro producto también usaría | una librería nueva o existente (las cuatro preguntas) |
| elegir adapter, leer una variable de entorno | la app: `settings.py` y `wiring/` |
| una pantalla o celda de Fabric | la app; el notebook solo importa y llama (una prueba de arquitectura lo garantiza) |
| un workflow de cliente | fuera de git: OneLake (`WORKFLOWS_DIR`); en el repositorio solo el schema y ejemplos saneados |

### Mover sin reescribir

Al trasladar código de un lugar (notebook, app) a otro: primero una prueba de caracterización que fija el comportamiento actual, con los valores esperados tomados del código antiguo; después el cuerpo se mueve tal cual y solo cambia lo que exige la capa (reloj inyectado, I/O detrás de un puerto), indicado en el commit; la misma prueba se ejecuta contra el código nuevo. El ejemplo completo es la caracterización del mantenimiento de surveys (SPEC-RM-52).

### Reglas que valen para todos

Identificadores en inglés; comentarios, documentos y commits en portugués. Conventional Commits. Nunca crédito de IA ni emoji en commit, PR o comentario. Ningún dato o nombre de cliente en el repositorio (ADR 014). Las pruebas cotidianas no hablan con servicios reales: ArcGIS, correo, checkpoint y Key Vault entran mediante falsos.

7 · Versión y entrega

## Cada unidad se actualiza por separado; la app solo en el release

Si modificas una unidad, incrementas solo su versión (`dev bump`). `dev check` falla si `src/` cambió sin bump. La app cambia de versión en `dev release`, que primero prueba el conjunto de dependencias.

- `uv run dev release field-sync-job patch` prueba el conjunto y la paridad, incrementa la versión de la app, ensaya el build y guarda el manifiesto en `.releases/field-sync-job.json` (versiones, sin hash).
- PR con el bump y el manifiesto. CI construye los wheels **una vez**, en Linux, y simula la promoción. En `main`, `release.yml` no construye nada: encuentra el artefacto del árbol, comprueba los hashes y crea la etiqueta `field-sync-job@X.Y.Z` y el GitHub Release.
- Homologación y producción (manuales, a partir del GitHub Release): los wheels van a Resources → Built-in y el smoke instala mediante el BOM y comprueba el sha256.

8 · Dónde estamos

## La refactorización del código terminó; falta el paso a Fabric

Las specs RM-00 a RM-60 están implementadas en el código, en commits que todavía se convertirán en PR. Lo que falta no es código: PR, entornos, release y las pruebas en Fabric.

**Oleadas 0–1**
Decisiones (ADR 008 a 018), baseline y paridad, seguridad, poda inicial, Python 3.13, trunk-based, manifiesto `unit.yaml`, build por conjunto de dependencias y BOM. RM-00 a RM-07

**Oleadas 2–4**
Las librerías: platform, arcgis, fabric, notifications, templating, tabular-export, document-rendering (entrada neutra) y los tres dominios. RM-10 a RM-32

**Oleada 5**
El producto `davbr_field_automation` compuesto y los archivos grandes divididos. RM-40, RM-41

**Oleada 6**
La app en `apps/field-automation/` con `wiring/`; la librería web; el mantenimiento de surveys fuera del notebook. RM-50, RM-51, RM-52

**Oleada 7**
Se retiraron los 9 paquetes antiguos y lo que sobraba en la raíz; la documentación y la KB se reescribieron y separaron por producto. RM-60

**A la espera de una decisión**
La poda del código que existe pero no se ejecuta en producción (RM-03, elementos M01 a M11): la recepción por webhook, el polling simple, el ETL Bronze/Silver/Gold, la sincronización de lookup y otras piezas menores. Para cada uno: eliminar, mantener como piloto con prueba de extremo a extremo o mantener.

9 · Oportunidades

## Dónde todavía se puede mejorar

Identificadas en el código, con el tamaño del esfuerzo. Ninguna bloquea el paso a Fabric. Las marcadas como decisión necesitan que alguien elija antes de que alguien programe.

Todas · Pequeñas · Medianas · Grandes o decisión

**Un solo motor Delta** Spark y delta-rs viven lado a lado en cada dominio · grande · decisión

Cada dominio tiene `adapters/spark/` y `adapters/delta_rs/` (y el checkpoint también SQLite y Azure SQL). La producción antigua ejecuta delta-rs; la nueva versión usa Spark porque el notebook Python de Fabric no tiene Python 3.13. Elegir uno solo reduce el mantenimiento a la mitad, pero cambia producción: es una decisión con mediciones, no una refactorización (ADR 016, D9 de RM-70).

**La poda M01 a M11** cuatro clases sin nadie que las instancie, y más · decisión

`WebhookProcessor`, `PollingProcessor`, `CsvUpdateOrchestrator` y `AttachmentPipeline` tienen cero instancias (recontado el 2026-11-06); el ETL y el lookup tampoco se construyen. El código que nadie ejecuta se deteriora sin avisar: mypy ya encontró dos defectos en esta lista. Véase `docs/kb/codigo-que-ninguem-liga.md`.

**Las pruebas del motor de PDF viven en el producto** 7.283 líneas y 7 archivos de prueba en la librería · mediano

La mayor parte de lo que prueba `davbr_document_rendering` está en `products/field-automation/tests/` (`reports/` y las pruebas de diseño y paginación). Un cambio en el motor solo lo detectan las pruebas del producto. Llevar a la librería las que no dependen de campo permite probar el motor por separado, que es una de las cuatro preguntas.

**Archivos de más de 600 líneas** cinco archivos en el límite · mediano

`pdf/report_pdf_renderer.py` (786), `maintenance/panel.py` de la app (731, las cuatro pantallas), `renderers/barcodes.py` (656), `timer_update_check_orchestrator.py` (611; `_check_and_sync` tiene unas 450 líneas) y `email_delivery_service.py` (603). El panel se divide fácilmente, una pantalla por módulo. Los orquestadores requieren caracterización previa.

**Defectos antiguos de campo** A06 a A19, de la lista de hallazgos · mediano

La renovación del token de ArcGIS (A06), el lookback aplicado una sola vez (A07), adjuntos y metadatos sin `retry_session` (A08), `workflow_id` en `list_checkpoints` de Azure SQL (A16), la partición en el `MERGE` de `workflow_execution_logs` (A17), la zona horaria explícita en templating (A19). Cada uno es pequeño; juntos están en RM-70.

**El producto depende de todas las librerías** y por eso no tiene contrato de dependencia · pequeño

El `unit.yaml` de `field-automation` declara las 10 librerías Python, por lo que no queda nada que `.importlinter` pueda prohibir. Conviene comprobar si todas se usan fuera de `adapters/`; retirar una declaración sobrante recupera el contrato.

**Lógica que todavía vive en un notebook** dos notebooks de mantenimiento con funciones propias · pequeño

`maintenance/manutencao_tabelas.ipynb` (3 funciones) y `maintenance/reduzir_delta_log.ipynb` (2) quedaron fuera de RM-52. El patrón ya existe: caracterizar, mover a la app o a `davbr_fabric.delta`; el notebook solo llama.

**Nombres privados reexportados por la app** `field_sync_job.workflow_check` · pequeño

La lógica de `check-workflow` pasó al producto (`workflows/validation`, `blank_templates`), pero la app todavía reexporta nombres con `_` porque los usan pruebas y notebooks. Cambiar los consumidores a la API pública del producto y cerrar la fachada.

**Pruebas de repositorio sueltas** 16 archivos en `tests/unit` y `tests/integration` · pequeño

Pruebas que vinieron de la estructura antigua y no pertenecen a ninguna unidad. Las que prueban una sola unidad van a su carpeta y pasan a ejecutarse en el `dev test --affected` correcto.

**Hook y CI comprueban docstrings de forma diferente** `flake8-docstrings` solo existe en el hook · pequeño

CI ejecuta flake8 sin el plugin, por lo que los códigos `D***` son invisibles allí (450 infracciones medidas en 2026-09). Alinear es una decisión: activarlo en CI haría fallar el build hoy; retirarlo del hook elimina la comprobación. Véase `docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md`.

10 · Para leer después

## Dónde está cada explicación

Arquitectura

- docs/ARQUITETURA.md (la referencia breve)
- docs/onboarding/arquitetura-monorepo.md (la clase, con el porqué de cada regla)
- docs/kb/decisoes/ (ADR 008 a 018)

Trabajar en el código

- CONTRIBUTING.md
- AGENTS.md y products/field-automation/AGENTS.md
- docs/kb/mapa-codigo.md

Entregar

- docs/versionamento-e-deploy.md
- deploy/fabric/README.md
- products/field-automation/docs/validacao-e-substituicao.md (probar y cambiar el job)

Estado y conocimiento

- products/field-automation/docs/estado-atual.md
- docs/kb/ y products/field-automation/docs/kb/
- docs/planning/refatoracao-monorepo/specs/README.md (estado de las specs)

Br-Automation · monorepositorio de la plataforma de automatización de ERM Brasil · imagen del código el 2026-11-12. El paso a paso para contribuir está en CONTRIBUTING.md.

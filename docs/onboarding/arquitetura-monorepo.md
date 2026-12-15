# Clase de incorporación: la arquitectura del monorepositorio `Br-automation`

**Para quién es:** quienes trabajarán en el repositorio, revisarán PR o explicarán la arquitectura a
otras personas (equipo, dirección, cliente interno). No presupone que conozcas el código antiguo.

**Estado descrito:** el código después de las oleadas 1 a 7 de la refactorización (SPEC-RM-10 a
RM-60), en 2026-11. Lo que todavía es un plan está marcado como **plan**. Los paquetes antiguos
`packages/davbr*` se retiraron en la SPEC-RM-60.

**Cómo leer:** las secciones 1 a 6 son la clase (el porqué y el cómo). Las secciones 7 a 9 son el
mapa del código actual. Las secciones 10 y 11 son el manual de contribución. Las secciones 12 a 14
son material para defender la arquitectura: cómo escala, los riesgos y las preguntas difíciles con respuesta.

> La referencia breve es [`docs/ARQUITETURA.md`](../ARQUITETURA.md), reescrita en la SPEC-RM-60 a
> partir de esta clase. Si ambas difieren, prevalecen esta clase y las ADR 008 a 018.

---

## Índice

1. [El problema que resuelve la arquitectura](#1-el-problema-que-resuelve-la-arquitectura)
2. [La arquitectura en una página](#2-la-arquitectura-en-una-página)
3. [Los conceptos, uno por uno](#3-los-conceptos-uno-por-uno)
4. [La regla entre unidades (D1)](#4-la-regla-entre-unidades-d1)
5. [La regla dentro de una unidad: capas y etapas](#5-la-regla-dentro-de-una-unidad-capas-y-etapas)
6. [Quién supervisa las reglas](#6-quién-supervisa-las-reglas)
7. [Recorrido por las unidades actuales](#7-recorrido-por-las-unidades-actuales)
8. [Una ejecución del job a través del código](#8-una-ejecución-del-job-a-través-del-código)
9. [Excepciones registradas y desviaciones conscientes](#9-excepciones-registradas-y-desviaciones-conscientes)
10. [Cómo contribuir sin romper la arquitectura](#10-cómo-contribuir-sin-romper-la-arquitectura)
11. [Versión, build, release y despliegue](#11-versión-build-release-y-despliegue)
12. [Cómo escala la arquitectura](#12-cómo-escala-la-arquitectura)
13. [Riesgos, costos y qué hacer con ellos](#13-riesgos-costos-y-qué-hacer-con-ellos)
14. [Preguntas difíciles, con respuesta](#14-preguntas-difíciles-con-respuesta)
15. [Glosario y dónde leer más](#15-glosario-y-dónde-leer-más)

---

## 1. El problema que resuelve la arquitectura

### 1.1 Lo que existe en producción

Un sistema: el **job de sincronización de campo** (`field-sync-job`). Se ejecuta programado en un
notebook de Microsoft Fabric y hace lo siguiente:

1. los equipos de campo rellenan formularios en **Survey123** (ArcGIS);
2. cada respuesta se convierte en un registro en una **layer** (tabla de ArcGIS), y las preguntas
   repetidas se convierten en **repeats** (tablas hijas);
3. un **workflow** (JSON) indica qué survey observar y qué salidas generar: PDF, Excel, CSV de
   vuelta en Survey123, correo;
4. en cada ejecución el job descubre qué cambió desde la última vez (**checkpoint**), genera las
   salidas, las guarda en OneLake, registra cada archivo entregado y solo entonces avanza el checkpoint.

### 1.2 Qué estaba mal en la estructura antigua

El mismo comportamiento estaba repartido en **9 paquetes** (`davbrcore`, `davbrgis`, `davbrarcgis`,
`davbrfabric`, `davbrpersistence`, `davbrdocuments`, `davbrnotifications`, `davbrautomation_core`,
`davbrautomation_field`) y una app. El problema no era la cantidad, sino la **mezcla**:

- motor genérico (lease, checkpoint, log) y regla de campo en el mismo paquete;
- `davbrarcgis`, que usa vocabulario de ArcGIS, importado por seis paquetes, incluido el motor de PDF;
- el motor de PDF esperaba datos «en formato de survey» (solo servía para campo);
- archivos de 1800 a 1950 líneas en los que dos personas no podían trabajar a la vez;
- configuración y datos de clientes versionados en el repositorio.

### 1.3 El objetivo

Recibir **productos nuevos** con el mínimo de refactorización. La cola conocida: un pipeline Fabric
de catálogo ESG, una API web que genera PDF de evaluación ESG, sitios con la identidad ERM y la
`plataforma-automacao` (notificación in-app). Cada uno necesita partes de lo que ya tiene campo
(checkpoint, lease, PDF, correo, Fabric), pero **ninguno** necesita el vocabulario de campo.

La pregunta que guía todo: **«¿puede un producto nuevo usar esto sin llevarse campo consigo?»**

---

## 2. La arquitectura en una página

```text
Br-automation/
├── apps/<produto>/<app>/          lo que SE EJECUTA por sí solo: job, API, CLI, sitio (composition root)
│   └── field-automation/field-sync-job/
├── products/<produto>/            lo que es de UN producto: sus reglas y vocabulario
│   └── field-automation/
├── libs/
│   ├── platform/                  infraestructura de cada app: config, log, http, tiempo
│   ├── integrations/              cliente de UN sistema externo: arcgis, fabric, notifications
│   ├── capabilities/              mecanismo técnico sin responsable de negocio: pdf, excel/csv, templating
│   ├── domains/                   regla de negocio GENÉRICA con estado: ejecución, checkpoint, artefacto
│   └── web/                       paquetes TypeScript: design system ERM
├── tooling/                       la CLI `dev`, las plantillas de `dev new`, el schema del manifiesto
├── deploy/fabric/                 cómo llega una app a Fabric (BOM, instalador, publicación)
├── tests/                         pruebas de todo el repositorio (arquitectura, paridad, despliegue)
├── docs/                          ADR, KB, planificación, esta clase
└── .releases/                     el BOM de cada release de app
```

```mermaid
flowchart TD
    APP["apps/field-automation/field-sync-job<br/>(lee entorno, construye, ejecuta)"]
    PROD["products/field-automation<br/>(reglas de campo)"]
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
    DOM -. "solo por la capa adapters" .-> INT
    DOM --> PLAT
    CAP --> PLAT
    INT --> PLAT
```

Las flechas solo descienden. Cuanto más abajo, más genérico, más estable y más personas dependen.
Cuanto más arriba, más específico y más rápido cambia.

Tres ideas resumen el diseño:

1. **Unidades con un solo papel**, cada una con manifiesto (`unit.yaml`), responsable y versión propia.
2. **Dependencia solo hacia abajo**, supervisada por una herramienta, no por buena voluntad.
3. **Dentro de cada unidad, Ports & Adapters**: la regla no sabe si los datos vienen de Spark,
   delta-rs, SQLite o memoria.

---

## 3. Los conceptos, uno por uno

### 3.1 Unidad

La **unidad** es el bloque del monorepositorio: una carpeta con `unit.yaml`, un paquete (un wheel,
en Python), pruebas propias, README y versión propia. Hoy hay 13: la app, el producto y once librerías.

El `unit.yaml` del producto, como ejemplo:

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

| Campo | Qué indica | Para qué sirve |
|---|---|---|
| `id` | nombre en kebab-case | aparece en `depends_on`, en `dev affected`, en las etiquetas de issue |
| `kind` | el papel (3.2) | decide de quién puede depender la unidad (sección 4) |
| `product` | responsable de negocio | obligatorio en `app` y `product`, prohibido en `libs/` |
| `lifecycle` | `production`, `pilot`, `prototype`, `deprecated` | una app `production` no puede depender de `prototype` |
| `owners` | quién aprueba | genera `CODEOWNERS` |
| `depends_on` | dependencias directas | genera `.importlinter` y el grafo de afectados |
| `stages` | etapas de `application/` (solo `domain` y `product`) | genera un contrato de capas entre las etapas |
| `pure_modules` | submódulos sin I/O (solo `integration`) | lo que `application/` y `ports/` de otros pueden importar |
| `runtime` | `fabric-job`, `fastapi-api`, `react-web`… (solo `app`) | elige la plantilla y la forma de empaquetar |
| `data.tables_owned` | tablas que escribe la unidad | quién es responsable de cada tabla |

Por qué un manifiesto **por unidad** y no un archivo central (ADR 012): con varios productos, un
archivo central produce conflictos de merge y obliga al responsable de un producto a editar el
manifiesto de los demás. Junto al código, cada responsable edita solo el suyo. Los propios
`unit.yaml` tienen a la plataforma en CODEOWNERS: nadie se declara responsable y aprueba su propio PR.

### 3.2 Los tipos de unidad (`kind`)

Esta es la parte más importante de la clase. Cada tipo responde a una pregunta diferente.

| Tipo | Carpeta | Responde | Ejemplos actuales | No entra |
|---|---|---|---|---|
| **platform** | `libs/platform` | «¿qué necesita **cada** app para existir?» | leer el entorno, `.env`, log, contexto de log, reintento HTTP sin filtrar credenciales, TLS del sistema, `utc_now` | regla de negocio; cliente de sistema externo |
| **integration** | `libs/integrations/<sistema>` | «¿cómo se habla con **este** sistema externo?» | `davbr_arcgis` (REST, token, modelos `PolledFeature`), `davbr_fabric` (Spark, OneLake, Key Vault), `davbr_notifications` (SES, Power Automate) | cuándo o por qué llamar; vocabulario de producto |
| **capability** | `libs/capabilities/<mecanismo>` | «¿qué **mecanismo** técnico sirve a cualquier producto?» | PDF a partir de un diseño JSON, Excel/CSV en bytes, tokens `{campo}` en texto | datos de negocio; tabla; dónde guardar |
| **domain** | `libs/domains/<conceito>` | «¿qué **garantía de negocio** genérica, con estado, vale para varios productos?» | lease con fencing (no ejecutar dos veces), checkpoint con CAS (no perder ni repetir cambios), rastreo de archivo entregado | vocabulario de un producto (survey, layer, COC) |
| **product** | `products/<produto>` | «¿qué pertenece **solo a este** producto?» | qué es un workflow de campo, cómo encontrar el registro raíz de un repeat, cuándo enviar correo | código que otro producto usaría |
| **app** | `apps/<produto>/<app>` | «¿qué **se ejecuta** y cómo se construye?» | leer el entorno, elegir Spark o delta-rs, construir adapters, CLI, notebooks | regla de negocio |
| **web** | `libs/web` | paquetes TypeScript compartidos | `@davbr/erm-design-system` | pantallas de producto |

**Atención a una palabra con dos sentidos: «dominio».**

- `libs/domains/` es un **tipo de unidad**: regla de negocio **genérica** (ejecución de workflow,
  checkpoint, artefacto).
- `domain/` es una **capa dentro** de cualquier unidad con capas: las entidades y reglas puras de
  **esa** unidad. El producto de campo tiene `domain/` (`ChangeSet`, `SurveyMappingConfig`);
  `davbr_workflow_execution` también tiene `domain/` (`WorkflowLease`, `WorkflowDescriptor`).

Cuando alguien pregunte «¿esto es dominio?», responde: «¿dominio-unidad (genérico, en
`libs/domains`) o dominio-capa (puro, dentro de la unidad)?».

#### Cómo diferenciar `capability` de `domain`

Ambas son genéricas. La diferencia es el **estado y la invariante de negocio**:

- el motor de PDF recibe un diseño y datos y devuelve bytes. No guarda nada, no tiene tabla ni una
  regla del tipo «nunca permitas que ocurra X». Es **capability**;
- el checkpoint guarda hasta dónde llegó un flujo, tiene tabla propia y garantiza «no retrocedas,
  no sobrescribas a quien escribió antes que tú» (CAS con versión). Es **domain**.

#### Cómo diferenciar `integration` de `capability`

- **integration** habla con **un sistema externo específico** y contiene su vocabulario (layer,
  `objectid`, `FeatureServer`). Sustituir ArcGIS por otro sistema es cambiar la integración;
- **capability** es un mecanismo que no depende de ningún sistema externo (generar PDF es igual en
  cualquier lugar).

### 3.3 App y composition root

La **app** es el único lugar que sabe «estoy en Fabric, uso delta-rs, envío correo por AWS». La app:

1. **lee el entorno**: solo en `settings.py` (hay un gate para ello);
2. **construye las piezas concretas** (el *composition root*): en `wiring/`, una fábrica por tema;
3. **ofrece puntos de entrada**: CLI, notebook, handler HTTP.

El resto del sistema recibe las piezas preparadas por constructor (**inyección de dependencias**).
Por eso el producto y las librerías se ejecutan en pruebas con fakes en memoria, sin Fabric ni ArcGIS.

La regla práctica: **si un archivo de la app supera las 300 líneas, probablemente tiene una regla
de negocio dentro**, y esta pertenece al producto. Hoy ningún archivo de la app supera las 300 líneas.

### 3.4 Puerto (port) y adaptador (adapter)

- **Puerto** es una interfaz (`typing.Protocol`) que indica **qué** necesita la unidad del mundo
  exterior: `PollingPort` («dime qué cambió en esta layer»), `UpdateCheckpointPort`,
  `ReportExportPort`.
- **Adapter** es la implementación concreta en una tecnología: `DeltaCheckpointStore` (Spark),
  `DeltaRsCheckpointStore` (delta-rs), `SQLite3CheckpointStore`, los de memoria.

**El puerto pertenece a quien lo usa** (ADR 008). El producto declara `UpdateCheckpointPort` porque
necesita checkpoint en su formato; la librería de checkpoint declara `CheckpointStorePort` en su
formato genérico; y un **puente** en `adapters/` del producto convierte uno en otro
(`UpdateCheckpointStore`). Así la librería nunca conoce el vocabulario del producto.

La única excepción registrada es el correo (ADR 018), en la sección 9.

### 3.5 Caso de uso, command, handler

Dentro de `application/`:

- **caso de uso / servicio**: coordina dominio y puertos para cumplir un objetivo («recorrer las
  layers, construir el changeset, generar salidas, avanzar el checkpoint»). No sabe qué tecnología
  está al otro lado de los puertos;
- **command**: una solicitud de acción, solo datos (`ProcessWebhookCommand`);
- **handler**: recibe un command y llama al servicio correcto.

### 3.6 Etapa (stage)

El producto de campo tiene tres **etapas** en `application/`, de arriba hacia abajo:

| Etapa | Qué hace | Puede importar |
|---|---|---|
| `sync_changes` | descubre qué cambió y orquesta la ejecución | `build_outputs`, `commit_outputs` |
| `build_outputs` | prepara los datos de cada salida, genera PDF/Excel, envía correo | `commit_outputs` |
| `commit_outputs` | escribe el CSV de vuelta en Survey123, lookup | ninguna de las dos |

Es el mismo principio de las capas, aplicado entre partes de un paquete grande. Sirve para dos
cosas: dos personas trabajan en etapas diferentes sin conflictos, y, si un día una etapa necesita
release propio, sale como paquete **sin refactorizar** (el grafo ya está limpio).

### 3.7 Módulo puro (`pure_modules`)

Una integración puede declarar submódulos **sin I/O** que otros pueden usar fuera de `adapters/`:

- `davbr_arcgis`: `attributes`, `models`, `ports`;
- `davbr_notifications`: `models`, `ports`.

Ejemplo: campo es, por definición, un producto ArcGIS, por lo que `application/` de campo usa
`PolledFeature` (un dataclass) de `davbr_arcgis.models`. El **cliente REST** de ArcGIS, que hace
llamadas de red, solo puede ser importado por `adapters/` y por la app.

### 3.8 Ciclo de vida (`lifecycle`)

| Valor | Significa | Regla |
|---|---|---|
| `production` | funciona en producción, con release | no depende de `prototype` |
| `pilot` | código real, la API todavía puede cambiar | las librerías nuevas nacen así; pasan a `production` en el primer release |
| `prototype` | experimento, sin consumidor de producción | el design system está aquí hasta el primer sitio |
| `deprecated` | se retirará | ninguna hoy (los 9 paquetes antiguos se retiraron en la SPEC-RM-60); queda fuera de las reglas de capas |

### 3.9 Conjunto de dependencias, BOM y release

- **Conjunto de dependencias** de una app: la app más todas las unidades de las que depende, directa
  o indirectamente. `field-sync-job` tiene 13 wheels en el conjunto.
- **BOM** (*bill of materials*): `.releases/<app>.json`, la lista exacta de wheel, versión y sha256
  del conjunto de un release. El notebook instala **el BOM**, comprobando el hash.
- **Release**: `dev release <app>` prueba el conjunto, incrementa la versión de la app, hace el
  build y guarda el BOM.

Detalles en la sección 11.

---

## 4. La regla entre unidades (D1)

### 4.1 La tabla

`tooling` valida `depends_on` de cada `unit.yaml` frente a esta tabla
(`tooling/src/davbr_tooling/manifest.py`, `ALLOWED_DEPENDENCY_KINDS`):

| La unidad es… | …puede depender de |
|---|---|
| `platform` | `platform` |
| `integration` | `platform` |
| `capability` | `platform`, `capability` |
| `domain` | `platform`, `capability`, `integration` (esta última solo mediante la capa `adapters/`) |
| `product` | `platform`, `capability`, `integration`, `domain` |
| `app` | todo, salvo otra app |
| `web` (TypeScript) | `web` |

Y lo que **nunca** ocurre:

- **un producto no importa otro producto**;
- **integration y capability no importan domain**;
- **el `domain/` (capa) de cualquier unidad no importa ninguna integración**;
- ciclos de dependencia (tooling los detecta).

### 4.2 Por qué existe cada regla

| Regla | Si no existiera |
|---|---|
| Un producto no importa otro producto | ESG importaría una función de campo «solo esta vez», y un cambio en campo rompería ESG. Dos productos acoplados ya no tienen release independiente. Si dos productos necesitan lo mismo, se promueve a `libs/` |
| Integration no importa domain | El cliente de ArcGIS pasaría a saber qué es un checkpoint. Sustituir o actualizar la API de ArcGIS arrastraría reglas de negocio |
| Capability no importa domain | El motor de PDF pasaría a depender de una tabla de rastreo. Una API que solo quiere generar PDF se llevaría Delta y Spark |
| Domain solo usa integration en `adapters/` | El checkpoint quedaría ligado a Spark. Con la regla, un sitio con SQLite usa el mismo checkpoint sin Spark (los adapters Spark solo se cargan al importarlos) |
| `domain/` sin integración, sin reloj, sin disco | La regla pura dejaría de poder probarse sin infraestructura y dependería del momento en que se ejecuta. `generated_at` se inyecta, no se lee de `datetime.now` |
| Sin ciclos | Dos unidades en ciclo son una sola unidad con dos nombres |

### 4.3 La excepción de transición (cerrada)

Mientras existieron los paquetes antiguos, un paquete `deprecated` podía depender de una unidad nueva
de `platform`, `integration` o `capability` (nunca de `domain`). Eso permitió mover el código por
partes, oleada a oleada. La excepción salió de `tooling` junto con los paquetes, en la SPEC-RM-60:
hoy D1 se aplica íntegramente a cada unidad.

### 4.4 El árbol de decisión «¿dónde pongo este archivo?»

```mermaid
flowchart TD
    A[Archivo nuevo] --> B{¿Se ejecuta por sí solo?<br/>main, handler, notebook,<br/>lee entorno, construye piezas}
    B -->|sí| APP[apps/produto/app]
    B -->|no| C{¿Pasa las 4 preguntas?}
    C -->|no| PROD[products/produto]
    C -->|sí| D{¿Habla con un sistema externo?}
    D -->|sí| INT[libs/integrations]
    D -->|no| E{¿Tiene estado y garantía de negocio genérica?<br/>lease, checkpoint, artefacto}
    E -->|sí| DOM[libs/domains]
    E -->|no| F{¿Cada app lo necesita?<br/>config, log, http, tiempo}
    F -->|sí| PLAT[libs/platform]
    F -->|no| CAP[libs/capabilities]
```

**Las cuatro preguntas** (ADR 008). Un código va a `libs/` cuando responde «sí» a todas:

1. ¿la API no contiene vocabulario de producto (nada de `survey`, `layer`, `COC` en la firma)?
2. ¿lo usaría otro tipo de producto de la cola?
3. ¿se puede probar por separado?
4. ¿tiene responsable?

En caso de duda, prefiere `libs/` **cuando moverlo después resulte caro** (la API pública se rompería
para todos los consumidores) y el producto **cuando la abstracción todavía sea una hipótesis**
(ningún segundo consumidor a la vista). En general, empezar en el producto y promover después es
el error menos costoso.

---

## 5. La regla dentro de una unidad: capas y etapas

### 5.1 Las capas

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

| Capa | Qué es | Puede importar | Ejemplo en campo |
|---|---|---|---|
| `domain/` | **qué** es el negocio: entidades, valores, reglas puras. Sin I/O, sin reloj, sin red | solo `domain/` y la stdlib | `ChangeSet`, `SurveyMappingConfig`, `PolledChange`, `UpdateCheckpoint` |
| `ports/` | interfaces de lo que la unidad necesita del exterior | `domain/` | `PollingPort`, `ReportExportPort`, `UpdateCheckpointPort` |
| `application/` | **cómo** ocurre un caso de uso | `domain/`, `ports/`, módulos puros de integración | `TimerUpdateCheckOrchestrator`, `SurveyMappingOrchestrator` |
| `adapters/<tecnologia>/` | implementación concreta de un puerto | todo lo anterior, más clientes de integración y bibliotecas de I/O | `adapters/onelake/`, `adapters/spark/`, `adapters/arcgis/` |

La ventaja práctica:

1. **Prueba sin infraestructura.** Toda la suite (más de 4000 pruebas) se ejecuta en la máquina en
   minutos, sin Fabric ni ArcGIS, porque `domain/` y `application/` reciben fakes.
2. **Cambiar de tecnología no afecta la regla.** Pasar de Spark a delta-rs, o de Power Automate a
   SES, solo modifica `adapters/` y el `wiring/` de la app. Eso fue exactamente lo que ocurrió con
   el correo (ruta AWS con failover) y el motor Delta (Fase 3).
3. **Un producto nuevo toma solo lo que necesita.** Instalar `davbr_incremental_processing` no trae Spark.

### 5.2 Carpetas que aparecen además de las capas

| Carpeta | Dónde | Qué es |
|---|---|---|
| `adapters/memory/` | librerías de domain | implementaciones en memoria: el modo local de la app usa los logs en memoria, y también las pruebas de quien consume la librería (C18; antes se llamaba `testing/`) |
| `adapters/spark/`, `adapters/delta_rs/` | librerías de domain y producto | los dos motores Delta, hermanos (ADR 016) |
| `models/`, `clients/` | integrations | estructuras del sistema externo (puras) y quien hace la llamada de red |
| `workflows/` | producto | qué es un workflow: config, registro, cargador, schema, validación, plantilla en blanco, vista previa |
| `wiring/`, `commands/`, `entrypoints/`, `notebooks/` | app | composición, comandos de CLI, bordes HTTP, notebooks de Fabric |

### 5.3 Etapas (el caso del producto)

El contrato de etapas se genera a partir del campo `stages` de `unit.yaml`. Hoy es lineal:
`sync_changes > build_outputs > commit_outputs`. Un ejemplo de por qué importa: en la SPEC-RM-41,
al dividir el orquestador del timer, el módulo `email_outcome` iba a `build_outputs`, pero hereda el
estado del timer (`sync_changes`). El contrato falló y el módulo quedó en `sync_changes`. **La regla
encontró el error de diseño antes de la revisión humana.**

---

## 6. Quién supervisa las reglas

Una regla que depende de la buena voluntad se deteriora. Aquí cada regla tiene una comprobación automática.

| Regla | Comprobación | Cuándo se ejecuta |
|---|---|---|
| `depends_on` respeta D1, sin ciclos, `production` no depende de `prototype`, existen `stages` y `pure_modules` | `dev check` (validación del manifiesto) | hook, CI (`architecture`) |
| Los imports respetan `depends_on`, capas, etapas, `domain/` sin integración, integración con I/O solo en `adapters/` | `.importlinter`, **generado** del manifiesto por `dev gen` (33 contratos hoy) | `dev check`, CI |
| Generados al día (`.importlinter`, `CODEOWNERS`) | `dev check` compara con lo que generaría `dev gen` | CI |
| Tipos | `mypy` (dentro de `dev check`) | CI |
| API pública de cada unidad | una prueba por unidad protege `__all__` (`test_<pacote>_public_api.py`) | pruebas |
| El comportamiento no cambia en la refactorización | `tests/paridade` (goldens de ejecuciones completas) | CI (`parity`) |
| Identificadores en inglés, comentarios en portugués | `tests/architecture/test_convencao_de_idioma.py` | pruebas |
| Solo `settings.py` lee el entorno; leaf recibe el valor por constructor | `test_configuracao_nos_leafs.py` y el `git grep` de la SPEC-RM-50 | pruebas |
| El notebook solo llama a la API de la app, no construye adapters | `test_notebooks_boundary.py`, `test_notebooks_chamam_api_real.py` | pruebas |
| El renderizador de PDF no usa partes privadas del motor | `test_renderizador_sem_acesso_privado.py` | pruebas |
| La dependencia usada está declarada en pyproject | `test_so_depende_do_core_declarado` (producto) y similares | pruebas |
| Seguridad | `bandit` frente a `.bandit-baseline.json` (un hallazgo nuevo bloquea) | CI (`security`) |
| Workflow de ejemplo válido | `validate_workflows.py` frente al schema | CI, pre-commit |
| Estructura de despliegue | `deploy/fabric/validate_structure.py` | CI, pre-commit |
| Revisa un responsable | `CODEOWNERS` generado de `owners`; el ruleset de `main` exige revisión | PR |

El flujo de un PR (ADR 009): rama corta a partir de `main`, PR pequeño directamente a `main`, check
agregado `ci-ok`, revisión de CODEOWNERS, squash. CI ejecuta las pruebas **de las unidades afectadas**
(`dev affected`, a partir del manifiesto y de `git diff`), no de todo el repositorio, salvo cambios
globales (`uv.lock`, por ejemplo).

---

## 7. Recorrido por las unidades actuales

Abreviaturas usadas en el código y los documentos: **PL** platform, **FA** field-automation, **WE**
workflow-execution, **IP** incremental-processing, **AL** artifact-lifecycle, **DR**
document-rendering.

### 7.1 `libs/platform` — `davbr_platform`

`configuration` (el parser único de entorno `env_str`/`env_bool`/`env_int`, `.env`, `host_of`),
`observability` (logging, contexto de log, captura de la ejecución en `run_logs`, perfil de ports),
`http` (reintento sin credenciales en el log, debug, TLS mediante el almacén de confianza del sistema),
`time.utc_now`, `naming` (regla del namespace de tabla).

**Por qué es un solo paquete** (ADR 013): cada app usa todos los submódulos y cada wheel adicional
es un archivo más en Fabric. **Riesgo**: convertirse en el nuevo `davbrcore`, donde cae todo lo que
«parece genérico» (R7). La defensa es el README con «lo que no entra» y el CODEOWNERS de la
plataforma en cada entrada.

### 7.2 `libs/integrations`

| Unidad | Qué contiene | Módulos puros |
|---|---|---|
| `davbr_arcgis` | token OAuth2, polling y `extractChanges`, consulta a layers, adjuntos, contenido de Survey123, listas de opciones del formulario, modelos y atributos | `attributes`, `models`, `ports` |
| `davbr_fabric` | runtime (Spark, token de OneLake), OneLake (`fs` mediante `notebookutils`), Delta (`table_bootstrap`: `CREATE TABLE IF NOT EXISTS` por adapter), secretos (cadena Key Vault → JSON → entorno) | — |
| `davbr_notifications` | contrato `EmailSenderPort` y `EmailSendResult`, canales SES (AWS), Power Automate y failover | `models`, `ports` |

### 7.3 `libs/capabilities`

| Unidad | Qué contiene | Por qué es genérico |
|---|---|---|
| `davbr_templating` | tokens `{campo}` en texto, solo stdlib | ruta de archivo, asunto de correo, cualquier texto |
| `davbr_tabular_export` | codec CSV y `ExcelExporter.export(sheets) -> bytes` | no sabe dónde guardar; quien guarda es el producto |
| `davbr_document_rendering` | motor de PDF: diseño JSON, secciones, `ReportPdfAdapter.render(layout, RenderData) -> bytes`, lint y schema del diseño, `resolve_asset_path` | entrada neutra: `RenderData` (colecciones y registros), adjunto por referencia opaca (`AttachmentRef`), etiqueta por `LabelResolver`. Campo convierte el survey en `RenderData` en el producto |

El motor de PDF es el mejor ejemplo de por qué existe la arquitectura: antes exigía `layers_data`,
`service_url` y `object_id` (formato de survey). Para que ESG generara un PDF tendría que fingir que
es un survey. La corrección (R1, SPEC-RM-23) cambió la API pública **durante** la refactorización,
porque después habría que refactorizar también cada producto nuevo.

### 7.4 `libs/domains`

| Unidad | Garantía que ofrece | Tablas |
|---|---|---|
| `davbr_workflow_execution` | **un workflow no se ejecuta dos veces al mismo tiempo** (lease con fencing token y heartbeat); despacho por tipo (`WorkflowDescriptor`, registro de handlers por `str`); agregación del resultado de la ejecución; logs por ejecución, por etapa y línea a línea; `WorkflowRunner` | `workflow_leases`, `workflow_execution_logs`, `flow_step_logs`, `run_logs` |
| `davbr_incremental_processing` | **no perder ni repetir cambios** (checkpoint genérico `source_id`/`stream_id`/`cursor`, CAS con versión y fencing, clave inyectada por `CheckpointKeyCodec`, mapa de columnas `ColumnMap`) | `update_checkpoints` |
| `davbr_artifact_lifecycle` | **saber qué se entregó y de dónde vino** (`GeneratedFile`, versión `_vN`, hash SHA-256, `ArtifactStorePort`, plantilla de ruta) | `generated_files` |

Cada una tiene adapters Spark, delta-rs, SQLite/SQL y memoria, y una **prueba de contrato** que
ejecuta la misma batería contra todos (una divergencia conocida queda como `xfail` estricto con el
número del hallazgo).

**Cómo no cambiaron las tablas de producción:** la librería es genérica (`source_id`, `stream_id`),
pero la tabla en producción tiene `survey_id` y `table_id`. La app pasa el **codec de clave heredado**
y el **mapa de columnas heredado** (R4). Un producto nuevo usa los nombres genéricos. Y cada
librería recibe un `namespace` (R6): dos productos en el mismo Lakehouse no mezclan tablas; campo
usa el namespace vacío, que conserva los nombres de siempre.

### 7.5 `products/field-automation` — `davbr_field_automation`

```text
davbr_field_automation/
├── domain/          change_tracking (ChangeSet), configuration (SurveyMappingConfig), mapping
│                    (MappingEngine), sync_changes (UpdateCheckpoint, PolledChange, clave),
│                    build_outputs (GeneratedFileLog, índice camada.campo -> valor, resultados
│                    del reprocesamiento)
├── ports/           polling, consulta, adjuntos, storage, CSV, Excel, informe, configuración,
│                    checkpoint, rastreo
├── application/
│   ├── sync_changes/    el timer: fachada TimerUpdateCheckOrchestrator sobre mixins (sonda,
│   │                    recorrido, checkpoint, registro raíz, replay, etapas, correo), el handler
│   │                    del motor, el mapper para WorkflowDescriptor, webhook, ETL, diagnóstico
│   ├── build_outputs/   fachada SurveyMappingOrchestrator sobre mixins (preparación, informe,
│   │                    correo, rastreo, escritura), ChangeSetBuilder, reprocesamiento
│   └── commit_outputs/  CSV de vuelta en Survey123, lookup
├── adapters/        arcgis (survey -> RenderData, etiquetas, adjuntos, CSV), onelake, filesystem,
│                    spark, polling_state, documents (guarda PDF y Excel), puentes sobre los
│                    motores (incremental_processing, artifact_lifecycle), codec de clave heredado
├── workflows/       WorkflowConfig, registro, cargador, preparación de config, registration
│                    (handlers en el motor), schemas, validation (schema, lint, resumen, datos de
│                    ejemplo, copias de correo), blank_templates, preview
└── pipeline.py      CampoPipeline: la ejecución, sobre lo que inyecta la app
```

Los ejemplos saneados de workflow están fuera del paquete, en `products/field-automation/workflows/`
(schema, `examples/`). **Los workflows de producción viven solo en OneLake** (`WORKFLOWS_DIR`, ADR 014).

### 7.6 `apps/field-automation/field-sync-job` — `field_sync_job`

```text
field_sync_job/
├── settings.py          el ÚNICO que lee el entorno (Settings.from_env)
├── vaults.py            qué Key Vault guarda cada secreto
├── settings_summary.py  resumen seguro (presencia y host, nunca valor)
├── wiring/              engine (decide el motor una vez), fabric (URIs abfss://), arcgis,
│                        persistence, observability, artifacts, documents, notifications,
│                        profiling, application (FieldProviders, build_providers)
├── providers.py         punto de entrada: build_providers, FieldProviders
├── main.py              run(): construye, captura el log de la ejecución, ejecuta el pipeline
├── cli.py               despacha los comandos (run, check-workflow, debug-timer, reprocess...)
├── commands/            diagnostics, observability_report, setup_lakehouse, workflow_check
├── workflow_check.py    fachada de la validación del producto (pruebas y notebooks importan desde aquí)
├── entrypoints/         webhook y lookup (HTTP; no montados en producción hoy)
└── notebooks/           jobs, setup, smoke, maintenance, diagnostics, validacao
```

### 7.7 `libs/web`, `tooling`, `deploy`, `tests`

- `libs/web/erm-design-system`: identidad visual ERM en TypeScript, `prototype` hasta el primer
  sitio (workspace pnpm en la raíz).
- `tooling/`: la CLI `dev` (`check`, `gen`, `affected`, `test`, `new`, `version`, `bump`, `build`,
  `release`), el schema de `unit.yaml` y las plantillas `python-lib`, `fabric-job`, `fastapi-api` y
  `react-web`.
- `deploy/fabric/`: `bom_install.py` (instala exactamente el BOM, comprobando sha256), `publish.py`
  (plan y sincronización de Built-in, smoke), `apps.yaml` (terceros que Fabric no trae),
  `validate_structure.py`.
- `tests/`: `architecture/` (gates globales), `paridade/` (goldens de ejecuciones completas),
  `deploy/`, y las pruebas de repositorio que no pertenecen a una unidad (`unit/`, `integration/`,
  `exposed_api/`).
- **`contracts/` todavía no existe.** Nace con el primer contrato entre procesos (el webhook como
  API, OpenAPI). Protocol Python no va allí: queda con quien lo usa.

---

## 8. Una ejecución del job a través del código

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
    participant IP as IP: checkpoint (vía puente de FA)

    NB->>APP: run()
    APP->>WI: build_providers(settings)
    WI->>WI: resolve_engine: spark | delta-rs | local
    WI-->>APP: FieldProviders (puertos preparados)
    APP->>APP: instala la captura de log (run_logs)
    APP->>PIPE: run(ejecutor del orquestador)
    PIPE->>TW: execute_all()
    TW->>WE: run_all(workflows)
    loop cada workflow habilitado
        WE->>WE: sondea has_work (opcional), obtiene la lease
        WE->>TU: handler.execute(descriptor)
        TU->>IP: lee el checkpoint de cada layer
        TU->>TU: recorre las layers (PollingPort), resuelve el registro raíz de los repeats
        TU->>SM: build(changeset) y commit(contexto)
        SM->>SM: PDF (DR vía ReportExportPort), Excel, correo, CSV, rastreo (AL)
        TU->>IP: avanza el checkpoint (CAS con versión y fencing)
        WE->>WE: guarda logs de ejecución y etapas, libera la lease
    end
    APP->>APP: desinstala la captura, devuelve el resultado
```

Observa quién sabe qué:

- solo la **app** sabe que existe Spark o delta-rs;
- solo el **producto** sabe qué son survey, layer y repeat;
- el **motor de ejecución** sabe de lease y ejecución, pero recibe el workflow como
  `WorkflowDescriptor` (id, tipo, payload opaco) y no conoce `WorkflowConfig` de campo;
- la **librería de checkpoint** guarda un `Checkpoint` genérico; el puente del producto lo traduce
  a `UpdateCheckpoint`.

**El orden que protege los datos:** el checkpoint solo avanza **después** de guardar las salidas.
Si la ejecución falla a la mitad, la siguiente reprocesa el mismo cambio en lugar de perderlo. La
protección de replay (firma de la sincronización) evita repetir lo ya entregado.

---

## 9. Excepciones registradas y desviaciones conscientes

Una arquitectura madura no es la que no tiene excepciones: es la que **sabe** cuáles tiene y por qué.

| Excepción | Por qué | Dónde está escrito |
|---|---|---|
| El puerto de correo lo publica el canal (`davbr_notifications.ports.EmailSenderPort`), no quien lo usa | el contrato es igual para cada producto y el failover depende de él | ADR 018 |
| `application/` de campo usa `PolledFeature` de `davbr_arcgis.models` | campo es un producto ArcGIS por definición; el modelo es puro. **No copiar** en un producto que no sea ArcGIS | `pure_modules`, R9 |
| Dos motores Delta (Spark y delta-rs) para cada tabla | elegir uno cambia producción; es una decisión con mediciones, no refactorización | ADR 016, RM-70 (D9) |
| El modo local usa SQLite para checkpoint y lease | el estado persiste entre ejecuciones locales; los logs y el rastreo están en memoria | RM-50 |
| Dos archivos de más de 600 líneas en el producto (`timer_update_check_orchestrator` 611, `email_delivery_service` 603) | `_check_and_sync` (unas 450 líneas) es la secuencia de la ejecución; dividirlo sería reescribir, fuera de una división sin cambio de comportamiento | RM-41 |
| `field_sync_job.workflow_check` reexporta nombres privados del producto | los usan pruebas y notebooks; la lógica pertenece al producto | RM-50 |

---

## 10. Cómo contribuir sin romper la arquitectura

### 10.1 Antes de cualquier cosa

```bash
uv sync --all-groups          # siempre con los grupos: sin ellos desaparece el grupo test
uv run dev check              # manifiesto, generados, import-linter y mypy
uv run dev test --affected    # pruebas de lo que tocó tu rama
uv run pytest -m paridade -q  # si modificaste el flujo de campo
```

Convenciones: Conventional Commits en portugués; identificadores en inglés, comentarios y
documentación en portugués; sin emojis en código, commits o PR; sin nombres de clientes en ningún
lugar del repositorio.

### 10.2 Caso A: cambiar algo en campo

1. Encuentra la capa mediante la tabla de la sección 5. La regla pura va a `domain/`; la
   coordinación, a la etapa correcta de `application/`; la tecnología, a `adapters/`.
2. ¿Necesitas algo nuevo del exterior? **Crea el puerto en `ports/`** y el adapter en `adapters/`.
   Constrúyelo en el `wiring/` de la app. Nunca importes un cliente de integración en `application/`.
3. ¿Cambió la API pública (`__all__`)? Actualiza la prueba de API pública en el mismo PR e
   incrementa la versión (`dev bump field-automation minor`).

### 10.3 Caso B: un producto nuevo

Ejemplo: el pipeline Fabric de catálogo ESG.

```bash
uv run dev new product esg-rating --product esg-rating \
    --depends-on platform fabric workflow-execution incremental-processing tabular-export
uv run dev new app esg-rating/catalog-etl --product esg-rating --runtime fabric-job \
    --depends-on esg-rating platform fabric workflow-execution incremental-processing
uv run dev gen      # .importlinter y CODEOWNERS
uv run dev check
```

Después:

1. **Vocabulario en el producto.** Qué es «catálogo», «evaluación», «emisor» queda en
   `products/esg-rating/domain/`. Nada de eso sube a `libs/`.
2. **Reutiliza las garantías.** Checkpoint: usa `davbr_incremental_processing` con
   `SimpleCheckpointKeyCodec` y los nombres de columna genéricos; **no** copies el codec heredado
   de campo. Lease y logs: `davbr_workflow_execution`, registrando tu handler por tipo (`str`).
3. **Namespace de tabla.** Pasa un `namespace` propio en cada adapter de una librería de dominio
   en el `wiring/` de la app. Sin esto, dos productos en el mismo Lakehouse mezclan tablas (R6).
4. **Declara las tablas** que escribe el producto en `data.tables_owned` de `unit.yaml`.
5. **Composition root en la app**: `settings.py` lee el entorno, `wiring/` construye, el producto
   recibe todo por constructor.
6. **Configuración de cliente fuera del código**: OneLake o Key Vault por entorno; en el
   repositorio solo schema y ejemplos sintéticos.
7. **No importes campo.** ¿Necesitas algo de campo? Aplica las cuatro preguntas: si pasa, muévelo
   a `libs/` (con el responsable de la librería); si no pasa, escribe tu versión.

### 10.4 Caso C: promover código a `libs/`

1. Responde a las cuatro preguntas por escrito en el PR.
2. Retira el vocabulario de producto de la API **antes** de mover (el motor de PDF es el modelo:
   el producto convierte su formato al formato neutro de la librería, en un adapter del producto).
3. Mueve con `git mv` (el historial viene con él) y cambia el import de **todos** los consumidores
   en el mismo PR, incluidos los notebooks (ADR 015). Sin shim, salvo consumidor fuera del repositorio.
4. La librería nace `pilot`, con README que indique qué hace y **qué no hace**, prueba de API
   pública y prueba de contrato si tiene adapters.

### 10.5 Caso D: una tabla nueva

1. Elige al responsable: la tabla pertenece a quien tiene la garantía (una librería de dominio o el producto).
2. Escribe el adapter **en ambos motores** mientras no se decida D9, más el de memoria.
3. El adapter Spark garantiza su propia tabla (`ensure_table`, sobre `davbr_fabric.delta.table_bootstrap`).
   `01_setup_lakehouse` de la app pasa a enumerarla en `commands/setup_lakehouse`.
4. Prueba de contrato ejecutada contra todos los adapters.
5. `namespace` desde el primer día.

### 10.6 Caso E: una integración nueva

`dev new integration <sistema>`. Cliente REST, autenticación y modelos del sistema. Declara en
`pure_modules` solo lo que no hace I/O. Nada de «cuándo llamar»: eso corresponde al producto.

### 10.7 Lista de comprobación de revisión de PR

- [ ] ¿El archivo está en la unidad y capa correctas (árbol 4.4 y tabla 5.1)?
- [ ] ¿`dev check` en verde, sin editar `.importlinter` o `CODEOWNERS` a mano?
- [ ] ¿Ningún `if cliente == ...` ni ningún nombre de cliente?
- [ ] ¿Entorno leído solo en `settings.py` de la app?
- [ ] ¿Cambió la API pública? ¿Prueba de API y versión actualizadas?
- [ ] ¿Cambió el comportamiento de campo? ¿Paridad en verde, o golden regenerado con justificación?
- [ ] ¿Adapter nuevo en ambos motores y en memoria, con prueba de contrato?
- [ ] ¿Archivo de la app por debajo de 300 líneas; del producto o librería por debajo de 600?
- [ ] ¿PR pequeño (`main` es la base de todos)?

### 10.8 Antipatrones que la revisión debe bloquear

| Antipatrón | Por qué es malo | Lo correcto |
|---|---|---|
| «Lo pondré en `platform`, es genérico» | `platform` se convierte en el nuevo `davbrcore` | las cuatro preguntas y el tipo correcto (¿capability? ¿domain?) |
| Carpeta `utils/`, `common/`, `core/` o `adapters/` de nivel superior | un lugar sin responsable atrae todo | la unidad que lo usa |
| Leer `os.environ` en una librería o en el producto | la prueba depende de la máquina; el valor real desaparece del diagnóstico | valor por constructor, leído en `settings.py` |
| `datetime.now()` en `domain/` | una regla que depende de cuándo se ejecuta no se puede probar | reloj inyectado (`utc_now` en la app o application) |
| Importar el client de integración en `application/` | la regla queda ligada a la tecnología | puerto en `ports/`, adapter en `adapters/` |
| Un producto importando otro | release acoplado | promover a `libs/` |
| Copiar el codec o mapa de columnas heredado de campo en un producto nuevo | perpetúa el formato antiguo | nombres genéricos |
| Notebook con regla de negocio | no tiene pruebas ni revisión real | caso de uso en el producto; el notebook solo llama |

---

## 11. Versión, build, release y despliegue

### 11.1 Versión independiente por unidad (ADR 002)

Cada unidad tiene su versión en su propio `pyproject.toml`. `dev bump <unidade> minor` modifica un
solo archivo. Las dependencias internas **no tienen versión fijada** (el workspace y `uv.lock`
resuelven), por lo que incrementar una librería no obliga a nadie a editar la declaración.

El número **no** es lo que garantiza la seguridad. Esta viene de dos cosas: el release prueba todo
el conjunto de dependencias de la app antes de incrementar su versión, y los límites reducen el
alcance de un cambio.

### 11.2 Un solo lock, Python 3.13 (ADR 010)

Un workspace `uv` y un `uv.lock` para todo el repositorio: una versión de cada biblioteca externa,
una actualización de seguridad para todos. Un producto solo obtiene su propio lock si `uv lock` no
puede resolver, y con una ADR.

### 11.3 Del código a Fabric

```text
uv run dev release field-sync-job patch   prueba las dependencias y paridad, incrementa la versión de la app,
                                          ensaya el build y guarda .releases/field-sync-job.json (sin hash)
PR con el bump y el manifiesto            CI construye los wheels una vez (Linux), guarda el
                                          artefacto y simula la promoción
merge en main                             release.yml: no construye nada; encuentra el artefacto del
                                          árbol, comprueba y crea la etiqueta field-sync-job@X.Y.Z
                                          y el GitHub Release
homologación y producción (manuales)      publica en Built-in y ejecuta el smoke; el mismo artefacto
```

- **Sube todo el conjunto de dependencias**, incluido lo que no cambió de número: el incidente del
  2026-09-01 fue un wheel con el mismo número y contenido diferente. El BOM (en el artefacto y en
  GitHub Release) tiene el sha256 de cada wheel, y `bom_install.py` rechaza un wheel que no coincide.
- **Elimina** los wheels antiguos de nuestras unidades; **conserva** los de terceros (`reportlab`).
- **Los entornos son promoción del mismo artefacto**, no builds diferentes.
- La app incrementa su versión **solo** en el release. Publicar un wheel suelto fuera de un release
  es la forma de romper producción en silencio.

---

## 12. Cómo escala la arquitectura

### 12.1 Más productos

Un producto nuevo cuesta: un `products/<p>` y un `apps/<p>/<app>`, generados por `dev new`, más su
regla. **Reutiliza** platform, integraciones, capabilities y domains sin copiar. Las simulaciones de la cola:

| Producto | Usa | No usa | ¿Cumple? |
|---|---|---|---|
| Nuevo cliente de campo | solo configuración (workflow JSON en OneLake) | código nuevo | sí; `if cliente` en el código es un defecto |
| Pipeline Fabric de catálogo ESG | platform, fabric, workflow-execution, incremental-processing, tabular-export | arcgis, field-automation | sí, con namespace y checkpoint genérico (preparados) |
| API web con PDF (ESG) | platform, document-rendering, notifications, artifact-lifecycle | arcgis, Spark | sí desde la entrada neutra del motor de PDF (RM-23) |
| Sitio | erm-design-system | Python | sí |

### 12.2 Más personas

- **Responsable por unidad** (CODEOWNERS generado): el equipo de ESG aprueba ESG; la plataforma aprueba las librerías.
- **Archivos pequeños y etapas con contrato**: dos personas trabajan en el mismo producto sin conflictos.
- **PR pequeño directamente a `main`** (trunk-based): el trabajo de un producto no espera al de otro.

### 12.3 Más CI

CI ejecuta solo las unidades afectadas por el diff, mediante el grafo del manifiesto. La ADR 011
fija la condición para cambiar la herramienta propia por **moon** (caché y grafo de tareas): CI de
PR de más de 15 minutos.

### 12.4 Más datos

- Cada librería de dominio acepta `namespace`: varios productos en el mismo Lakehouse sin colisiones.
- El checkpoint genérico acepta cualquier `source_id`/`stream_id`, con clave y columnas inyectadas.
- Adapters para Spark, delta-rs, SQL y memoria: el producto elige el motor según el entorno.

### 12.5 Más aislamiento (microservicio)

ADR 003: un microservicio es una **opción de extracción caso por caso, no una meta**. El diseño ya
tiene las conexiones para extraer: los puertos (`Protocol`) se convierten en contratos de red,
`WorkflowRunner` recibe descriptores opacos, los límites están impuestos. Extraer todo por
principio produciría un **monolito distribuido**: el mismo acoplamiento, ahora con latencia y fallos parciales.

Para el aislamiento contractual de un cliente, la ADR 014 prevé: el producto de ese cliente va a
un repositorio propio y consume `libs/` por un feed interno.

---

## 13. Riesgos, costos y qué hacer con ellos

| # | Riesgo o costo | Estado | Mitigación |
|---|---|---|---|
| R1 | motor de PDF con entrada en formato de survey | **resuelto** (RM-23: `RenderData`) | — |
| R2 | renderizadores usando partes privadas del motor | **resuelto** (`RenderContext`; gate `test_renderizador_sem_acesso_privado`) | — |
| R3 | `barcodes.py` nació del ID de la muestra del COC | **abierto**: el módulo todavía describe la muestra en comentarios y textos | revisar cuando un segundo producto use la sección `barcode_list` |
| R4 | generalizar checkpoint y artefacto sin cambiar la tabla | **resuelto** (codec y mapa de columnas inyectados; una prueba protege la fila guardada) | — |
| R5 / D9 | dos motores Delta: cada adapter por duplicado, divergencias | **abierto, por decisión** | prueba de contrato común; elegir con mediciones en RM-70 |
| R6 | tablas sin namespace | **resuelto** (`namespace` en cada adapter) | — |
| R7 | `davbr_platform` se convierte en un depósito | **permanente** | README «lo que no entra», CODEOWNERS de la plataforma |
| R8 | librería diseñada sin segundo consumidor | **permanente** | revisar la API mirando la cola; puerto hermano para un canal nuevo |
| R9 | copiar el uso de modelos ArcGIS en `application/` | **permanente** | regla escrita; solo la usa un producto «del sistema» |
| R10 | producto en un solo paquete (unas 12 mil líneas) | **controlado** | contratos de etapa; separar cuando necesite release propio |
| — | un solo lock: un conflicto de dependencia bloquea a todos | bajo hoy | lock propio con ADR, si se demuestra |
| — | trunk-based: un error que pase CI cae en la base de todos | inherente | PR pequeño, gates fuertes, flag para trabajo incompleto |
| — | el historial de git todavía tiene datos de clientes | **abierto** | reescribir el historial es decisión del responsable |
| — | regla de negocio en notebook de mantenimiento | **abierto** | spec propia (siguiente etapa) |
| — | la paridad cubre las rutas de los goldens, no todas | inherente | caracterización antes de modificar una ruta sin golden |

### El costo honesto de la arquitectura

- **Más archivos y más indirección.** Encontrar «dónde ocurre» exige conocer las capas. Esta clase
  y el mapa de la KB existen para eso.
- **Más wheels en el despliegue** (13 hoy). Compensado por el despliegue del conjunto, con BOM y hash.
- **Puente entre formatos** (producto ↔ librería). Es el precio de que la librería no conozca el producto.
- **Adapters por duplicado** hasta D9.

---

## 14. Preguntas difíciles, con respuesta

**«¿Por qué un monorepositorio y no un repositorio por producto?»**
Porque lo que comparten los productos (checkpoint, lease, PDF, correo, Fabric) es mucho y cambia
junto con quien lo usa. En un repositorio por producto, cada cambio de librería se convierte en
release, publicación en feed y actualización en N repositorios. En el monorepositorio, el cambio y
todos los consumidores entran en el mismo PR, con las pruebas de todos. La excepción (cliente con
exigencia contractual de aislamiento) está prevista en la ADR 014.

**«¿El monorepositorio no se convierte en un monolito?»**
No, si los límites están supervisados por herramientas. Aquí lo están: 33 contratos de import
generados del manifiesto, regla D1 validada, CODEOWNERS por unidad, versión y release por unidad.
Monolito es cuando cualquier cosa importa cualquier cosa; aquí un import incorrecto hace fallar CI.

**«¿Por qué no microservicios?»**
Véanse 12.5 y ADR 003. Tenemos las conexiones para extraer; extraer sin motivo es pagar red, fallos
parciales y operación por un acoplamiento que seguiría existiendo.

**«¿Por qué el producto de campo es un solo paquete con 12 mil líneas?»**
ADR 013. Cada wheel adicional es un archivo más en Fabric y un punto más de incidentes de despliegue.
El paralelismo viene de las carpetas, los contratos de etapa y CODEOWNERS. Si una etapa necesita
release propio, sale como paquete sin refactorizar.

**«¿Por qué tantas librerías pequeñas, entonces?»**
Porque cada librería tiene un consumidor potencial diferente y un motivo diferente para cambiar:
el PDF cambia con el diseño, el checkpoint con la garantía de datos, ArcGIS con la API de Esri. Un
paquete «core» con todo hacía que ESG se llevara ArcGIS.

**«¿Por qué el puerto pertenece a quien lo usa? ¿No es duplicación?»**
Es deliberado. Si la librería de checkpoint impusiera el formato de campo, ESG guardaría `survey_id`.
Con el puerto del lado de quien lo usa y un puente en el adapter, la librería sigue siendo genérica
y cada producto habla su propio idioma. La única excepción (correo) está registrada y justificada (ADR 018).

**«¿Por qué mantener Spark y delta-rs al mismo tiempo?»**
Elegir uno cambia el comportamiento de producción (lease, CAS, lotes de etapas divergen). Una
refactorización estructural no decide eso. El costo doble es conocido y temporal, con una prueba de
contrato común hasta la decisión D9 (ADR 016).

**«¿Por qué no usar moon o Nx desde ahora?»**
ADR 011. La herramienta propia resuelve afectados, generación y release sin dependencias nuevas.
La condición para cambiar está escrita (CI de PR de más de 15 minutos), y el manifiesto `unit.yaml`
sigue siendo la fuente de las reglas con cualquier herramienta.

**«¿Qué impide que alguien se salte la arquitectura?»**
Las comprobaciones de la sección 6. Saltársela exige editar `unit.yaml` (que tiene a la plataforma
como responsable en CODEOWNERS) o los generados (que `dev check` detecta). Lo que la herramienta no
detecta (lugar incorrecto para una regla, abstracción prematura) corresponde a la revisión, con la
lista de comprobación 10.7.

**«¿Cómo sé que la refactorización no cambió el comportamiento?»**
Paridad: ejecuciones completas de campo guardadas como golden antes de la refactorización y
comparadas en cada commit. Más de 4000 pruebas, bandit frente a baseline y smoke en Fabric
(homologación) antes de producción. Los puntos en que el comportamiento cambió deliberadamente
(hallazgos A11, A12, A13) se corrigieron en commits propios antes de los movimientos.

**«¿Y si un producto nuevo necesita algo que solo tiene campo?»**
Las cuatro preguntas. Si es genérico, se promueve a `libs/` sin el vocabulario (como el motor de PDF).
Si no lo es, el producto nuevo escribe el suyo. Nunca importa campo.

**«¿Dónde está la configuración de cada cliente?»**
Fuera del código: workflows en OneLake de cada entorno (`WORKFLOWS_DIR`), secretos en Key Vault
(uno por sistema, mapa en `vaults.py`). En el repositorio, solo schema y ejemplos sintéticos (ADR 014).

**«¿Cuánto cuesta un producto nuevo?»**
El esqueleto sale en minutos (`dev new product`, `dev new app`). El costo real es la regla del
producto y el `wiring/` de la app. Lo que campo tardó meses en acertar (no ejecutar dos veces, no
perder cambios, rastrear lo entregado, PDF a partir de JSON) viene preparado.

**«¿Qué pasa si Fabric cambia o desaparece?»**
Fabric está concentrado en `davbr_fabric`, en los adapters Spark y delta-rs de las librerías de
dominio y en el `wiring/` de la app. Las reglas y los casos de uso no cambian. Los adapters SQLite,
SQL y memoria ya existen y se ejercitan en CI, lo que demuestra que las librerías no dependen de Fabric.

**«¿Cuál es el mayor riesgo hoy?»**
Tres: decidir el motor Delta (D9) antes de que crezca la divergencia; la regla de negocio que todavía
vive en un notebook de mantenimiento; y los datos de clientes en el historial de git.

---

## 15. Glosario y dónde leer más

| Término | Significado |
|---|---|
| Unidad | carpeta con `unit.yaml`, paquete, pruebas y versión propios |
| `kind` | papel de la unidad: platform, integration, capability, domain, product, app, web |
| Composition root | el lugar que construye las piezas concretas: el `wiring/` de la app |
| Puerto / adapter | interfaz de lo que se necesita / implementación en una tecnología |
| Puente | adapter del producto que traduce el formato del producto al de la librería |
| Etapa | parte de `application/` con contrato de capa propio |
| Módulo puro | submódulo de integración sin I/O, importable fuera de `adapters/` |
| Conjunto de dependencias | la app y todas sus dependencias |
| BOM | lista de wheels, versiones y sha256 de un release |
| Paridad | goldens de ejecuciones completas que prueban que la refactorización no cambió el comportamiento |
| Namespace | prefijo que separa las tablas de cada producto en el mismo Lakehouse |
| Lease / fencing token | bloqueo de workflow con número creciente que invalida a un propietario anterior |
| CAS | escritura condicionada a la versión esperada; impide sobrescribir a quien escribió antes |
| Checkpoint | hasta dónde ha procesado un flujo |
| Changeset | lo que cambió en una layer y en los repeats desde el checkpoint |
| Workflow | JSON que indica qué observar y qué salidas generar |
| Layer / repeat | tabla de ArcGIS / tabla hija de preguntas repetidas |

Lectura, en orden:

1. [ADR 008 a 018](../kb/decisoes/README.md): las decisiones, con opciones y consecuencias.
2. [Mapa del código](../kb/mapa-codigo.md): dónde está cada cosa hoy.
3. [Guía de la estructura objetivo](../planning/refatoracao-monorepo/guia-estrutura-alvo.md): cada
   unidad, archivo por archivo, y las simulaciones.
4. [Decisión de diseño](../planning/refatoracao-monorepo/decisao-desenho-monorepo-multiproduto.md):
   el árbol completo y las correcciones C01 a C23.
5. [Estado de las specs](../planning/refatoracao-monorepo/specs/README.md): qué hizo cada oleada y
   qué falta.
6. [Versionado y despliegue](../versionamento-e-deploy.md) y [deploy/fabric](../../deploy/fabric/README.md).
7. El README de cada unidad: qué hace y, principalmente, qué **no** hace.

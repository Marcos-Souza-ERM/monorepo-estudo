# Arquitectura de la plataforma davbr

> La referencia breve: los tipos de unidad, el árbol, las reglas de dependencia y de capas, quién las
> supervisa y cómo crear una unidad nueva. La explicación extensa, con el porqué de cada regla, un
> recorrido por las unidades, una ejecución del job a través del código y los casos de contribución,
> está en la [clase de arquitectura](onboarding/arquitetura-monorepo.md). Las decisiones que
> sustentan esto son las ADR 008 a 018, en [kb/decisoes/](kb/decisoes/README.md).
>
> Versión, build, release y despliegue: [versionamento-e-deploy.md](versionamento-e-deploy.md).

---

## 1. El árbol

```text
Br-automation/
├── apps/<produto>/<app>/      lo que SE EJECUTA por sí solo: job, API, CLI, sitio (composition root)
├── products/<produto>/        lo que pertenece a UN producto: sus reglas y vocabulario
├── libs/
│   ├── platform/              infraestructura de cada app: configuración, log, http, tiempo
│   ├── integrations/          cliente de UN sistema externo: arcgis, fabric, notifications
│   ├── capabilities/          mecanismo técnico sin responsable de negocio: pdf, excel/csv, templating
│   ├── domains/               regla de negocio genérica con estado: ejecución, checkpoint, artefacto
│   └── web/                   paquetes TypeScript: el design system ERM
├── tooling/                   la CLI `dev`, las plantillas de `dev new` y el schema del manifiesto
├── deploy/fabric/             cómo llega una app a Fabric: BOM, instalador, publicación
├── tests/                     pruebas de todo el repositorio: arquitectura, paridad, despliegue
├── scripts/                   utilidades que no son unidades (plantillas en blanco, GitHub)
├── docs/                      ADR, KB de la plataforma, planificación, la clase, el legado
└── .releases/                 el BOM de cada release de app
```

Hoy hay 13 unidades: la app `field-sync-job`, el producto `field-automation` y once librerías (diez
Python y una TypeScript). La lista actual está en el `unit.yaml` de cada una; `uv run dev version`
las muestra todas.

## 2. La unidad y el manifiesto

Cada carpeta que es una unidad tiene un `unit.yaml` junto al código ([ADR 012](kb/decisoes/012-manifesto-unit-yaml.md)):

| Campo | Qué indica |
|---|---|
| `id` | el nombre de la unidad (`field-automation`, `arcgis`) |
| `kind` | el tipo: `platform`, `integration`, `capability`, `domain`, `product`, `app`, `web` |
| `product` | a qué producto pertenece (solo para `product` y `app`) |
| `language` | `python` o `typescript` |
| `lifecycle` | `production`, `pilot`, `prototype` o `deprecated`; una app `production` no depende de `prototype` |
| `owners` | quién revisa |
| `depends_on` | las unidades que puede importar, y solo esas |
| `pure_modules` | los módulos de una integración sin I/O, que la `application/` de quien la usa puede importar |
| `stages` | las etapas del producto, de arriba hacia abajo (véase la sección 5) |
| `runtime` | dónde se ejecuta la app: `fabric-job`, `fastapi-api`, `azure-function`, `react-web`, `cli` |
| `data.tables_owned` | las tablas que escribe la unidad, para quien escribe datos |

`.importlinter` y `.github/CODEOWNERS` se **generan** a partir del manifiesto (`uv run dev gen`);
nunca se editan a mano.

## 3. Los tipos y la regla entre ellos (D1)

`tooling` valida `depends_on` de cada unidad frente a esta tabla
(`ALLOWED_DEPENDENCY_KINDS`, en `tooling/src/davbr_tooling/manifest.py`):

| La unidad es… | …puede depender de |
|---|---|
| `platform` | `platform` |
| `integration` | `platform` |
| `capability` | `platform`, `capability` |
| `domain` | `platform`, `capability`, `integration` (esta última, solo mediante la capa `adapters/`) |
| `product` | `platform`, `capability`, `integration`, `domain` |
| `app` | todo, salvo otra app |
| `web` (TypeScript) | `web` |

Y lo que nunca ocurre: un producto no importa otro producto; integration y capability no importan
domain; la capa `domain/` de cualquier unidad no importa ninguna integración; no hay ciclos de dependencia.

**¿Dónde va el código nuevo?** Va a `libs/` cuando responde «sí» a las cuatro preguntas de la
[ADR 008](kb/decisoes/008-estrutura-apps-products-libs.md):

1. la API no contiene vocabulario de producto;
2. otro tipo de producto de la cola lo usaría;
3. se puede probar por separado;
4. tiene responsable.

En caso de duda, elige la librería cuando moverlo después resulte caro. Entre los tipos de librería:

- **integration** habla con UN sistema externo y no conoce reglas de negocio;
- **capability** es un mecanismo técnico reutilizable (generar PDF, exportar Excel) sin estado de negocio;
- **domain** es una regla de negocio genérica con estado (lease, checkpoint, rastreo de archivos);
- **platform** es lo que usa cada app (leer el entorno, log, http, reloj). Cuidado con «es genérico,
  va a platform»: así nació el antiguo `davbrcore`.

## 4. Dentro de una unidad: Ports & Adapters

`domain` y `product` tienen capas, de arriba hacia abajo:

```text
adapters/      habla con el mundo: Spark, delta-rs, SQLite, disco, ArcGIS, correo
application/   los casos de uso: orquestan puertos, no saben de dónde vienen los datos
ports/         los contratos (Protocol/ABC) que usa application
domain/        la regla pura: sin reloj, sin I/O, sin integración
```

- Una capa solo importa las inferiores (contrato `camadas` en `.importlinter`).
- El reloj y el I/O llegan por parámetro: `domain/` recibe `now`, nunca llama a `datetime.now`.
- La integración con I/O solo entra mediante la capa `adapters/`; `application/` y `ports/` solo
  pueden usar sus `pure_modules` (los modelos y atributos de ArcGIS, el contrato de correo).
- El puerto pertenece a quien lo usa. Única excepción: `davbr_notifications` publica `EmailSenderPort`
  como contrato del canal ([ADR 018](kb/decisoes/018-excecao-porta-publicada-pelo-canal.md)).

## 5. Las etapas del producto

El producto `field-automation` divide `application/` en etapas, y una etapa no importa la superior
(contrato `etapas`):

```text
maintenance      el mantenimiento de surveys (panel y vigilante): usa el reprocesamiento y lee checkpoint
sync_changes     buscar los cambios en ArcGIS (timer, webhook, ETL)
build_outputs    preparar las salidas: documento, correo, reprocesamiento
commit_outputs   devolver al mundo: CSV de vuelta, lookup
```

## 6. La app (composition root)

La app es el único lugar que lee el entorno, elige los adapters (Spark o delta-rs, Fabric o local) y
construye todo. En `field_sync_job`, `settings.py` es el único que lee variables de entorno y `wiring/`
tiene una fábrica por tema (motor, OneLake, ArcGIS, persistencia, logs, artefactos, documentos, correo,
mantenimiento); `providers.py` es el punto de entrada. La app no está sujeta al lint de las reglas
de capas: existe para importar todo.

Los notebooks de Fabric son envoltorios: instalan los wheels mediante el BOM, indican el entorno y
llaman a la app. Ninguna regla vive en una celda; las pruebas de arquitectura lo garantizan.

## 7. Quién supervisa

| Regla | Herramienta | Dónde se ejecuta |
|---|---|---|
| tipo y `depends_on` (D1), ciclo, versión | `tooling` (`dev check`) | hook de pre-push y CI |
| importación entre unidades, capas y etapas | `.importlinter` generado (`dev lint-imports`) | hook y CI |
| tipos | mypy (`dev check`) | hook y CI |
| archivos generados actualizados | `dev check` | hook y CI |
| el notebook solo llama a la app, sin secretos literales | `tests/architecture/` | pytest |
| el job sigue igual | `tests/paridade/` (`pytest -m paridade`) | CI |

El hook y CI ejecutan el mismo `dev check`, deliberadamente
([nota](kb/hook-e-ci-precisam-checar-a-mesma-coisa.md)).

## 8. Crear una unidad nueva

```bash
uv run dev new <kind> <id> --depends-on <ids> --dry-run   # muestra los archivos
uv run dev new <kind> <id> --depends-on <ids>             # crea
uv run dev new app <produto>/<app> --runtime fabric-job    # app: fabric-job, fastapi-api o react-web
uv run dev gen                                            # regenera .importlinter y CODEOWNERS
uv run dev check
```

Las plantillas están en `tooling/templates/` (`python-lib`, `fabric-job`, `fastapi-api`, `react-web`).
La unidad nace con el nombre final `davbr_<nome>` ([ADR 015](kb/decisoes/015-nomes-finais-na-onda.md)),
`lifecycle: prototype` o `pilot`, pruebas y README. Los detalles de los casos (cambiar campo, producto
nuevo, promover a `libs/`, tabla nueva, integración nueva) están en la sección 10 de la
[clase](onboarding/arquitetura-monorepo.md).

## 9. Hacia dónde puede ir esto

Hoy la plataforma es un monolito modular: unidades aisladas por límites de código, ejecutándose en el
mismo runtime, sin red entre ellas. Un microservicio es una opción de extracción, ejercida caso por caso
cuando hay un motivo concreto (escala, equipo responsable, cadencia de despliegue, tecnología), y no
una meta ([ADR 003](kb/decisoes/003-microservico-e-opcao-nao-meta.md)). Los puertos ya separan a quien
llama de quien implementa, y la app ya aísla «construir» de «la lógica»; lo que faltaría para extraer
un servicio (límite de datos en Lakehouse, contrato de red en lugar del puerto en memoria) está en la
sección 12 de la [clase](onboarding/arquitetura-monorepo.md).

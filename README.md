> **Traducción en curso:** esta rama todavía no está completamente traducida al español.
> Los documentos `CONTRIBUTING.md` y `docs/onboarding/arquitetura-monorepo.md` siguen pendientes.

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_001.jpg" alt="ERM Brasil" width="100%"/>
</p>

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/ERM_Symbol_Master_RGB.svg" alt="Logo ERM" width="72" height="72"/>
</p>

<h1 align="center">Br-Automation</h1>
<p align="center"><strong>Monorepositorio del equipo de automatización de ERM Brasil — biblioteca <code>davbr</code> + convenciones de proyecto</strong></p>

## Qué es este repositorio

`Br-Automation` es **la plataforma viva** de automatización de ERM Brasil: **un único monorepositorio**,
donde productos, apps y las librerías `davbr_*` crecen lado a lado y comparten el mismo código.
Un proyecto nuevo de la familia **no se convierte en un repositorio nuevo**, sino en una **unidad
nueva aquí dentro** (`uv run dev new`), que hereda todo lo que ya existe.

También **contiene** un kit de convenciones reutilizables: base de conocimiento, protocolo de
decisión, ramas/CI y un frontend con la identidad ERM. Nacieron aquí y están disponibles para
**copiarlas** cuando un trabajo realmente necesita vivir en un repositorio separado.

> **Dos naturalezas, una principal.** El corazón de este repositorio es la **plataforma viva**: crece
> en el mismo lugar. Las convenciones son lo **secundario**: un kit para *copiar* cuando un proyecto
> está genuinamente separado (otro lenguaje, despliegue o producto independiente).

## La plataforma (monorepositorio davbr) — lo principal

Cada proyecto de la familia `davbr` que comparte la stack **vive en este monorepositorio**, dividido
en tres tipos de ubicación:

| Carpeta | Qué guarda | Hoy |
|---|---|---|
| `apps/<produto>/<app>/` | lo que se ejecuta por sí solo (job, API, CLI, sitio): lee el entorno, construye y ejecuta | `field-automation/field-sync-job`, el job de campo en Fabric |
| `products/<produto>/` | las reglas y el vocabulario de un producto | `field-automation` (`davbr_field_automation`) |
| `libs/` | lo que es reutilizable entre productos: plataforma, integraciones, capacidades y dominios genéricos | 10 librerías Python `davbr_*` y el design system ERM |

La dependencia solo desciende (app → producto → libs), supervisada por una herramienta. Cada unidad
tiene **su propia versión** y se ejecuta por sí sola; la app solo cambia de versión en el release,
después de las pruebas.

- **Empieza aquí:** [CONTRIBUTING.md](CONTRIBUTING.md), el paso a paso de extremo a extremo
  (máquina, issue, rama, PR, barreras, versión, despliegue en Fabric), y la guía visual
  [docs/onboarding/br-automation-por-dentro.html](docs/onboarding/br-automation-por-dentro.html):
  el mapa de las carpetas, las reglas y una ejecución del job, en una página interactiva. GitHub no
  muestra HTML: descarga el archivo (o ábrelo desde el clon) y ábrelo en el navegador.
- **Arquitectura** (tipos de unidad, reglas entre ellas, capas, quién supervisa):
  [docs/ARQUITETURA.md](docs/ARQUITETURA.md). La explicación extensa, con el porqué de cada regla:
  [docs/onboarding/arquitetura-monorepo.md](docs/onboarding/arquitetura-monorepo.md).
- **Versión, release y despliegue** (versión por unidad, release de la app con pruebas, BOM con hash,
  homologación y producción): [docs/versionamento-e-deploy.md](docs/versionamento-e-deploy.md).
- **Dónde está cada cosa:** [docs/kb/mapa-codigo.md](docs/kb/mapa-codigo.md).
- **El producto de campo** (estado, KB, guía de agente):
  [products/field-automation/README.md](products/field-automation/README.md).

```bash
uv sync --group dev --group test               # el entorno (siempre con los grupos)
uv run dev new <kind> <id> --depends-on <ids>  # unidad nueva (véase tooling/README.md)
uv run dev check                               # manifiesto, generados, import-linter y mypy
uv run dev affected                            # unidades que afecta tu rama
uv run dev test --affected                     # las pruebas de esas unidades
uv run dev bump <unidade> patch                # incrementa SOLO esa unidad
uv run dev release <app> patch                 # prueba el resultado y lo empaqueta para despliegue
```

## Visión de futuro

Hoy la plataforma es un **monolito modular**: unidades instalables, aisladas por límites de código
impuestos por `import-linter`, todas en el mismo runtime, sin red entre ellas. Es una **estrategia
deliberada**: construir primero con límites bien definidos y extraer un servicio de red solo cuando
haya un motivo concreto (escala, equipo responsable, cadencia de despliegue o tecnología diferente).
Un microservicio es una opción de extracción, no una meta
([ADR 003](docs/kb/decisoes/003-microservico-e-opcao-nao-meta.md)).

Lo que ya apunta en esa dirección: cada **app** ya es un proceso desplegable por separado; los
**puertos** ya separan a quien llama de quien implementa; y el **producto** no importa otro producto.
Lo que faltaría para extraer un servicio (límite de datos en Lakehouse, contrato de red en lugar
del puerto en memoria) está en la [clase de arquitectura](docs/onboarding/arquitetura-monorepo.md),
sección 12.

## Las convenciones reutilizables (kit) — lo secundario

Cuatro piezas que la plataforma ya usa y que **un repositorio nuevo y separado** puede copiar para
nacer con el mismo estándar ERM, en lugar de reconstruirlas desde cero:

1. **Base de conocimiento destilada** (`docs/kb/`): el resumen que la IA lee primero en vez de
   volver a explorar el código en cada sesión, y que una persona nueva lee antes del documento extenso.
2. **Protocolo de decisión auditable** (`.github/agents/`, `.claude/`): cada problema, decisión o
   camino no obvio pasa por un rito de doble comprobación antes de convertirse en nota, en vez de
   depender de la intuición de quien estaba conectado en ese momento.
3. **Convención de ramas/CI lista** (`.github/workflows/`, `scripts/`): trunk-based, con `main`
   protegida por ruleset y PR obligatorio desde el primer commit, sin tener que reabrir la discusión
   en cada repositorio nuevo.
4. **Identidad ERM para sitios** (`libs/web/erm-design-system`) y una **plantilla de sitio React**
   (`tooling/templates/react-web`): shell de navegación, tokens de diseño, logos e iconos oficiales
   ya extraídos de la Plataforma Unificada ERM, para que el proyecto nazca con apariencia ERM en vez
   de genérica. Sitio nuevo: `uv run dev new app <produto>/<app> --runtime react-web`.

La instalación de estas convenciones en un repositorio separado se explica en [Cómo copiar el kit a un repositorio separado](#cómo-copiar-el-kit-a-un-repositorio-separado).

## Visión general

```mermaid
flowchart TB
    subgraph REPO["Br-Automation — plataforma viva (monorepositorio davbr)"]
        direction LR
        UNITS["apps/ · products/ · libs/<br/>las unidades crecen aquí"]
        TOOL["tooling/ (uv run dev)<br/>scaffold · check · bump · release"]
        KIT["convenciones (kit)<br/>docs/kb · .claude · .github · libs/web"]
    end
    NEW["Proyecto davbr<br/>misma stack"] -->|"se convierte en una unidad aquí dentro"| UNITS
    REPO -. "copiar las convenciones" .-> SEP["Repositorio separado<br/>otro lenguaje / producto independiente"]
```

## Qué hay aquí

```text
apps/field-automation/field-sync-job/   el job de campo (composition root) y los notebooks de Fabric
products/field-automation/              el producto de campo: dominio, puertos, casos de uso, adapters
  docs/                                 la KB, el estado actual y el legado del producto
  AGENTS.md                             la guía de quien trabaja en el producto (persona o IA)
libs/
  platform/                             davbr_platform: configuración, log, http, tiempo
  integrations/                         davbr_arcgis, davbr_fabric, davbr_notifications
  capabilities/                         davbr_document_rendering, davbr_tabular_export, davbr_templating
  domains/                              davbr_workflow_execution, davbr_incremental_processing, davbr_artifact_lifecycle
  web/erm-design-system/                @davbr/erm-design-system: la identidad ERM (SPEC-RM-51)
tooling/                                `uv run dev`: manifiesto unit.yaml, gates, afectados, scaffold, build, release
  templates/                            las plantillas de `dev new`: python-lib, fabric-job, fastapi-api, react-web
deploy/fabric/                          BOM, instalador (bom_install.py) y publicación en Built-in
tests/                                  pruebas del repositorio: arquitectura, paridad, despliegue
scripts/                                plantillas en blanco, validador de workflows, rulesets y GitHub
.releases/                              el BOM de cada release de app
pyproject.toml, uv.lock                 el workspace uv (Python 3.13) y el lock único
.importlinter, .github/CODEOWNERS       GENERADOS desde unit.yaml por `uv run dev gen`
package.json, pnpm-workspace.yaml       el workspace Node: libs/web, la plantilla y los sitios

docs/
  ARQUITETURA.md                        tipos de unidad, reglas entre ellos, capas, quién supervisa
  versionamento-e-deploy.md             versión por unidad, release de la app, BOM, entornos
  onboarding/arquitetura-monorepo.md    la clase de arquitectura, con el porqué de cada regla
  onboarding/br-automation-por-dentro.html  la guía visual: carpetas, reglas, ejecución del job (abrir en navegador)
  branch-strategy.md                    trunk-based: el modelo de ramas y el gate por CI
  kb/                                   la base de conocimiento de la PLATAFORMA (índice: kb/README.md)
    decisoes/                           las ADR (001 a 018, menos las del producto)
  planning/                             los planes y las specs de la refactorización (refatoracao-monorepo/)
  examples/                             el uso de la app como biblioteca
  legado/                               historial: la absorción del campo y el resumen antiguo

.claude/                                el hook de actualización de la KB y el comando /kb-sync
.github/
  agents/                               el agente y el protocolo de decisión A → B → C
  prompts/kb-sync.prompt.md             el /kb-sync en Copilot Chat
  workflows/ci.yml, release.yml         la CI (agregada en el check "CI OK") y el release por app
```

## Cómo copiar el kit a un repositorio separado

> Este es el camino **secundario**: solo cuando el trabajo sea genuinamente un repositorio separado
> (otro lenguaje, producto o despliegue independiente). Un proyecto Python `davbr` de la misma stack
> **no** hace esto: se convierte en un paquete aquí mismo (véase [La plataforma](#la-plataforma-monorepositorio-davbr--lo-principal)).

1. Copia las carpetas `docs/kb/`, `.claude/` y `.github/agents/` completas a la raíz del repositorio
   nuevo. Si el proyecto ya tiene `.claude/settings.json` o `.github/agents/`, **fusiona el contenido**
   en lugar de sobrescribirlo: no descartes hooks o agentes que ya existan allí.
2. El hook de actualización **ya funciona en ambos**: la documentación oficial de Copilot indica
   `.claude/settings.json` como uno de los lugares que lee su propio sistema de hooks (junto a
   `.github/hooks/*.json`), por lo que `kb-freshness.sh` funciona igual en Claude Code y Copilot en
   VS Code; no hace falta duplicarlo ni adaptarlo. Lo que **no** se comparte es el comando de barra:
   `.claude/commands/kb-sync.md` solo existe para Claude Code. Por eso el kit ya incluye
   `.github/prompts/kb-sync.prompt.md`, con el mismo contenido en el formato que Copilot Chat reconoce
   como `/kb-sync`.
3. Pega el siguiente bloque en el `CLAUDE.md` (o equivalente) del proyecto nuevo: es lo que hace que
   alguien (o la IA) *use* la KB en lugar de que solo exista en el repositorio:

   ```markdown
   ## La regla de la fuente destilada

   `docs/kb/` es la **fuente destilada**: léela primero y acude al código o a los documentos extensos
   solo cuando no responda. No sustituye a `docs/`: resume y señala. Cuando difieran, prevalece el
   **código**; corrige la nota. Mapa de las fuentes extensas: [docs/kb/fontes/README.md](docs/kb/fontes/README.md).

   ## La regla de captura

   Al terminar una tarea que produjo conocimiento no obvio — un problema, una decisión, un camino
   que costó encontrar — **escribe la nota y avisa después**, en una lista breve. No preguntes si
   puedes hacerlo. El diff del PR es donde se revisa, como en cualquier código.

   **Lo que sustituye la aprobación es el protocolo, no la intuición.** Decidir *si* se convierte en
   nota, *qué* nota y *dónde* va pasa obligatoriamente por el rito A → B → C de
   [.github/agents/skills/decision-protocol.md](.github/agents/skills/decision-protocol.md), con el
   papel de las empresas a cargo de
   [.github/agents/software-engineer.agent.md](.github/agents/software-engineer.agent.md). Solo después
   del protocolo se escribe.

   La Empresa B tiene **tres preguntas obligatorias** en este contexto:

   1. **¿Está fundamentada en el código o solo en otro documento?** Una nota destilada de otra nota
      destilada es repetición que envejece el doble. Si el asunto no se verificó en la fuente, el
      veredicto es leer primero el código, no escribir más rápido.
   2. **¿La KB ya cubre esto?** Antes de declarar una laguna, abre las notas vecinas.
   3. **¿Esto es conocimiento o es un mapa?** Un documento que solo necesita encontrarse se convierte
      en una línea en `docs/kb/fontes/README.md`, no en una nota. El número correcto de notas nuevas
      suele ser cero.

   Cada nota lleva `cobre:` en el frontmatter, con la ruta más específica que todavía la representa, y
   una línea en el índice `docs/kb/README.md`; usa la plantilla en `docs/kb/templates/nota-padrao.md`
   (o `docs/kb/templates/decisao-padrao.md` para ADR).

   **Nunca** incluyas en una nota el valor de una variable de entorno, credencial, token, cadena de
   conexión, ID de recurso o entorno, ruta absoluta de máquina o correo de una persona. Las notas van
   a git. Cita el **nombre** de la variable, nunca el valor.
   ```

   El rito A → B → C detrás de ese párrafo, resumido:

   ```mermaid
   sequenceDiagram
       participant Dev as Persona/IA
       participant A as Empresa A (propuesta)
       participant B as Empresa B (auditoría escéptica)
       participant C as Empresa C (arbitraje)
       Dev->>A: Formula la solución inicial
       A->>B: La envía para auditoría
       alt Convergencia
           B-->>Dev: Valida — continúa hacia la entrega
       else Divergencia
           B->>C: Informa del fallo o del camino alternativo
           C-->>Dev: Decide entre A y B con base en datos
       end
   ```

4. Completa `docs/kb/glossario.md`, `docs/kb/gotchas.md`, `docs/kb/mapa-codigo.md` y
   `docs/kb/fontes/README.md` a medida que el proyecto nuevo gane contenido real: nacen vacíos
   deliberadamente.

## Convención de ramas y CI

Cada proyecto nuevo nace trunk-based: solo `main`, que recibe cambios únicamente por PR, nunca
mediante push directo. Paso a paso completo en [docs/branch-strategy.md](docs/branch-strategy.md); resumen:

1. Copia `.github/workflows/ci.yml`, `scripts/setup-rulesets.sh` y `docs/branch-strategy.md` al
   repositorio nuevo.
2. Después de crear el repositorio en GitHub, ejecuta `scripts/setup-rulesets.sh --apply` (requiere
   [GitHub CLI](https://cli.github.com/) instalada y autenticada con una cuenta de administrador).
   Deja solo squash merge y crea los rulesets de `main` (PR, `CI OK`, revisión de CODEOWNERS, sin
   force-push) y de las etiquetas de release `*@*`.
3. Edita `.github/workflows/ci.yml`: en `Br-Automation` es la **CI real de la plataforma** (lint,
   import-linter, pruebas en Python 3.13 (3.14 informativo), seguridad y build de los wheels de Fabric).
   En un repositorio separado, adapta los jobs a la stack de destino: el esqueleto que conviene copiar
   es el agregado `CI OK` (job `ci-ok`), la única comprobación que exige el ruleset.

## Frontend (React + MVVM, identidad ERM)

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_004.jpg" alt="Hero ERM Brasil" width="49%"/>
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_013.jpg" alt="Hero ERM Brasil" width="49%"/>
</p>

Scaffold de frontend extraído del frontend de la Plataforma Unificada ERM (solo lectura: no se hizo
ninguna modificación allí): misma identidad visual, mismo shell de navegación, misma arquitectura
MVVM. **La identidad ERM (colores, logos, tipografía, iconos) siempre es literal**: no conviertas la
marca en genérica; cambia solo lo que es específico del negocio de origen.

Composición del shell (`app/App.tsx`):

```mermaid
flowchart TB
    TopBar["TopBar — franja de la marca"] --> AppRail["AppRail — rail de servicios (NAV_ITEMS)"]
    AppRail --> Sidebar["Sidebar — elementos del servicio activo"]
    Sidebar --> AppSheet["AppSheet — hoja elevada con el contenido"]
    AppSheet --> Screen["Screen — pantalla real del servicio (ej.: ExampleView)"]
    HomeHub["HomeHub — inicio cuando ningún servicio está activo"] -.-> AppSheet
```

### Qué vino literalmente (marca ERM)

- **Tokens de diseño** (`styles/erm.css` de la librería): paleta oficial (verdes + Mint), tipografía
  Cambria/Verdana, radius y sombras, todos con el motivo del valor documentado (contraste medido,
  WCAG), copiados sin alteraciones.
- **Logos** (5 SVG) y **182 iconos oficiales** de la biblioteca ERM en `public/brand/` de la
  librería, numerados (`General_001.svg` … `General_182.svg`), sin nombre semántico. Elige visualmente
  los que tengan sentido, ponlos en `brand-icons.json` del sitio y ejecuta `pnpm icons` para generar
  el mapa tipado.
- **6 fotos de hero** (`public/brand/hero/`) usadas en la franja de entrada del inicio.

### Qué vino como estándar, no como copia literal

- **Shell de navegación** (`TopBar` + `AppRail` + `Sidebar` + `AppSheet` + `HomeHub`): rail de iconos
  que en escritorio queda en el lateral y en el móvil (≤900px) se convierte en una barra fija en la
  parte inferior; el mismo concepto de SharePoint/Minerva de ERM. La cantidad de iconos está dirigida
  por `lib/nav.ts` (`NAV_ITEMS`): 1 elemento = 1 icono; sin RBAC integrado, los componentes solo
  reciben la lista ya preparada.
- **Arquitectura MVVM**: `models/` (contratos), `views/` (pantallas), `lib/` (reglas puras/configuración),
  `i18n/` (catálogo + provider). Sin router ni librería de UI: la navegación es estado, como decidió
  el proyecto de origen (evita una dependencia grande para un shell de pocos componentes).
- **Pantalla de ejemplo** (`views/example/ExampleView.tsx`) y la navegación de ejemplo (`lib/nav.ts`)
  existen solo para que el estándar sea visible al ejecutarse: bórralas y sustitúyelas por las
  pantallas reales del proyecto.

### Qué **no** vino (decisión registrada)

- **RBAC de renderizado** (`Subject`, filtro de visibilidad por rol, puerto `AuthProvider`) no se
  generó en el scaffold: los roles del proyecto de origen son de negocio y no se generalizan. El
  estándar queda **recomendado** para quien implemente autorización real:
  [docs/kb/decisoes/001-rbac-de-renderizacao-recomendado.md](docs/kb/decisoes/001-rbac-de-renderizacao-recomendado.md).

### Cómo empezar un sitio nuevo

1. `uv run dev new app <produto>/<app> --runtime react-web` (antes con `--dry-run`, para ver los
   archivos). El sitio nace en `apps/<produto>/<app>`, vinculado a `@davbr/erm-design-system`.
2. `pnpm install` en la raíz y `pnpm --filter @davbr/<app> build`: confirma que el sitio compila
   antes de modificarlo.
3. Edita `src/lib/nav.ts`: cambia `NAV_ITEMS` por los servicios y pantallas reales. Elige los iconos
   mirando los SVG en `libs/web/erm-design-system/public/brand/icons/`, ponlos en
   `brand-icons.json` y ejecuta `pnpm icons`.
4. Borra `src/views/example/` y crea las vistas reales en `src/views/<dominio>/`.
5. Si el proyecto necesita autorización de renderizado, implementa el estándar de la ADR 001 **desde
   cero, con los roles del propio proyecto**: no copies un `authz.ts` de otro lugar.

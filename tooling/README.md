# `tooling` — la herramienta de desarrollo del monorepositorio

`uv run dev <comando>`. Decisión: [011](../docs/kb/decisoes/011-tooling-proprio-antes-de-moon.md).

## Qué hace

- **Manifiesto** ([decisión 012](../docs/kb/decisoes/012-manifesto-unit-yaml.md)): lee y valida los
  `unit.yaml` frente a [schema/unit.schema.json](schema/unit.schema.json) y frente a las reglas que el schema
  no alcanza: identificadores únicos, `depends_on` existente, grafo sin ciclos, regla de dependencia de D1,
  `production` sin depender de `prototype`, `pyproject.toml` coherente con `depends_on` y cada
  unidad resuelta desde el workspace (nunca desde PyPI).
- **Generados** (`dev gen`): `.importlinter` y `.github/CODEOWNERS`. Nunca se editan a mano;
  `dev check` falla cuando lo que está en el commit difiere de lo generado.
- **Gate único** (`dev check`): manifiesto, generados actualizados, import-linter y mypy. Es el mismo
  en el hook y en CI.
- **Afectados** (`dev affected`, `dev test --affected`): archivos modificados → unidades → consumidores.
- **Unidad nueva** (`dev new`): a partir de [templates/](templates/). Valida el identificador antes de escribir,
  compila lo generado y vuelve a validar el manifiesto; si algo falla, deshace todo. Un app acepta
  `<produto>/<app>` y `--runtime fabric-job|fastapi-api|react-web`; `--dry-run` solo enumera. El
  `react-web` es un sitio que funciona de verdad (entra en `pnpm -r build`): `dev new` copia la carpeta y
  cambia el nombre del paquete y el título. Una app Python entra por su ruta en los `members` del workspace,
  porque el glob `apps/*` exigiría `pyproject.toml` en `apps/<produto>/`.
- **Versión, build y release** (`dev version`, `dev bump`, `dev build`, `dev release`):
  - `dev build <app>` genera el conjunto de dependencias del app en `dist/<app>/`: los wheels, el
    `requirements.lock`, el BOM con sha256 y el instalador del notebook;
  - `dev release <app> <parte> [--dry-run]` prueba el conjunto y la paridad, incrementa la versión
    del app y guarda el BOM en `.releases/<app>.json`. La etiqueta la crea `release.yml` (SPEC-RM-07).
- **Gate de versión** (dentro de `dev check`): ¿cambió `src/` de una unidad desde el último release
  de un app que la usa sin aumentar su versión? Falla. Necesita el historial de git (en CI,
  `fetch-depth: 0`).

Configuración que no pertenece a ninguna unidad (responsables predeterminados y de la plataforma,
rutas globales del cálculo de afectados): [repo.yaml](repo.yaml).

## Qué NO hace

- No publica nada: la etiqueta `<app>@<versão>`, el GitHub Release y el despliegue corresponden a
  `release.yml` y a [deploy/fabric/](../deploy/fabric/README.md).
- No ejecuta flake8 ni isort: siguen en pre-commit y en el job de lint de CI, con los plugins
  fijados allí.
- No participa en el despliegue de Fabric: es una herramienta de desarrollo, fuera de `libs/` y `products/`.

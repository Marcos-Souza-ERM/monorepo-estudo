# Guía de contribución — Br-Automation

Este es el paso a paso **completo** para trabajar en este repositorio: desde una máquina sin
configurar hasta el código ejecutándose en producción en Fabric. Está escrito para quienes empiezan.
Si sigues las secciones en orden, no necesitas adivinar nada.

> **Referencias.** Esta guía explica «cómo hacerlo». El «por qué» de cada regla está en:
> [AGENTS.md](AGENTS.md) (convenciones, válidas para personas e IA),
> [docs/branch-strategy.md](docs/branch-strategy.md) (ramas, CI, CODEOWNERS),
> [docs/versionamento-e-deploy.md](docs/versionamento-e-deploy.md) (versión, release, Fabric),
> [docs/ARQUITETURA.md](docs/ARQUITETURA.md) (unidades y límites) y
> [docs/kb/](docs/kb/README.md) (problemas conocidos). Cuando esta guía y una de ellas difieran,
> **prevalece el código**: avisa en el canal del equipo y corrige el documento en un PR.
>
> **Cuidado con `docs/template-ia/`.** Es un kit de plantillas genéricas reutilizado de otros
> proyectos (habla de Ruff, ESLint, MSAL, Harness y cobertura del 80 %). **No** contiene las reglas
> de este repositorio. Las reglas de aquí son las de esta guía.

## Índice

1. [Reglas innegociables](#1-reglas-innegociables)
2. [Preparar la máquina (una vez)](#2-preparar-la-máquina-una-vez)
3. [El mapa del repositorio en 2 minutos](#3-el-mapa-del-repositorio-en-2-minutos)
4. [Del problema al merge: el flujo completo](#4-del-problema-al-merge-el-flujo-completo)
5. [Las barreras: qué te bloquea, dónde y cómo resolverlo](#5-las-barreras-qué-te-bloquea-dónde-y-cómo-resolverlo)
6. [CODEOWNERS: quién puede aprobar qué](#6-codeowners-quién-puede-aprobar-qué)
7. [Versionado](#7-versionado)
8. [Análisis para despliegue y release](#8-análisis-para-despliegue-y-release)
9. [Operación en Microsoft Fabric](#9-operación-en-microsoft-fabric)
10. [Pruebas](#10-pruebas)
11. [Estándares de código](#11-estándares-de-código)
12. [Errores comunes y cómo resolverlos](#12-errores-comunes-y-cómo-resolverlos)
13. [Puntos pendientes (lo que todavía no protege)](#13-puntos-pendientes-lo-que-todavía-no-protege)
14. [Ayuda, seguridad y base de conocimiento](#14-ayuda-seguridad-y-base-de-conocimiento)

---

## 1. Reglas innegociables

Se aplican a **todos** los mensajes de commit, títulos y descripciones de PR, issues y comentarios,
hechos por una persona **o por IA**:

1. **Nunca hagas commit ni push directamente en `main`.** Cada trabajo sale de una rama nueva a
   partir de `origin/main` y vuelve mediante PR, con squash merge.
2. **Nunca acredites a la IA como coautora.** Está prohibido `Co-authored-by:` de Copilot, Claude,
   GPT y similares. `Co-authored-by:` es solo para personas. Si tu herramienta de IA añade esta línea
   automáticamente, elimínala antes de hacer commit.
3. **Es obligatorio declarar el uso de IA; está prohibido atribuirle autoría.** La declaración va en
   la sección «Uso de IA» de la plantilla del PR.
4. **Sin emojis ni iconos** en commits, PR, issues o comentarios.
5. **Idioma:** identificadores de código (variables, funciones, clases) en **inglés**; comentarios,
   docstrings, documentación y mensajes de commit en **portugués**. Una prueba rechaza notebooks con
   variables en portugués.
6. **Nunca omitas un hook** con `git commit --no-verify` o `git push --no-verify`. Si un hook se
   bloquea por algo que no es tuyo, pide ayuda (sección 14). CI ejecuta las mismas comprobaciones y
   también fallará.
7. **Nunca incluyas secretos en un commit** (contraseña, token, cadena de conexión, clave) ni el
   **valor** de una variable de entorno, ID de workspace/lakehouse, ruta absoluta de tu máquina o
   correo de una persona. Cita el **nombre** de la variable. `.env` nunca va a git. ¿Hubo una
   filtración? Sigue [SECURITY.md](SECURITY.md), no abras una issue.
8. **No difundas nombres de clientes** por el código, nombres de archivo, commits o notas
   ([ADR 014](docs/kb/decisoes/014-confidencialidade-de-cliente-no-repositorio.md)).
9. **No ejecutes pruebas autenticadas de forma rutinaria.** Las pruebas marcadas `real_api` y
   `azure_sql` hablan con servicios reales. Filtra siempre con
   `-m "not real_api and not azure_sql"` (sección 10).
10. **Quien abre el PR responde por cada línea**, incluidas las escritas por IA. Si no puedes
    explicar un fragmento, no entra (sección 4.9).

---

## 2. Preparar la máquina (una vez)

El equipo usa Windows corporativo. Los comandos siguientes son para **PowerShell**. Si algo falla,
lee [docs/kb/ambiente-local-no-windows.md](docs/kb/ambiente-local-no-windows.md): cubre la política
`AllSigned`, `uv` fuera del PATH y otras dificultades conocidas.

### 2.1 Herramientas

| Herramienta | Para qué | Cómo instalar | Cómo comprobar |
|---|---|---|---|
| Git | versionado | `winget install --id Git.Git -e` | `git --version` |
| uv | Python, dependencias, comandos del proyecto | `winget install --id=astral-sh.uv -e` | `uv --version` |
| Python 3.13 | versión oficial del repositorio ([ADR 010](docs/kb/decisoes/010-python-3-13-e-lock-unico.md)) | `uv python install 3.13` | `uv run python --version` |
| pre-commit | los hooks locales (sección 5) | `uv tool install pre-commit` y después `uv tool update-shell` (añade `%USERPROFILE%\.local\bin` al PATH) | `pre-commit --version`, en una terminal **nueva** |
| GitHub CLI | issue, rama vinculada a issue, PR | **sin administrador**: el zip de la sección 2.1.1 (`winget` pide administrador y falla con `1602`); después `gh auth login` | `gh auth status`, en una terminal **nueva** |
| Node 20+ y pnpm 9 | **solo** para trabajar en el frontend (`libs/web/`) | `winget install OpenJS.NodeJS.LTS` y después `corepack enable` | `pnpm --version` |

Después de instalar, **cierra y vuelve a abrir VS Code por completo**: hereda el PATH del momento
en que se abrió.

#### 2.1.1 GitHub CLI sin administrador

`winget install --id GitHub.cli` usa el instalador MSI, que instala para todos los usuarios y por
eso pide administrador. Sin administrador termina con `Installer failed with exit code: 1602`
(«You cancelled the installation»). La opción que funciona es la versión portátil, en tu perfil,
desde PowerShell normal:

```powershell
$versao = "2.103.3"   # la más reciente en https://github.com/cli/cli/releases
$destino = "$env:LOCALAPPDATA\Programs\gh"
$zip = "$env:TEMP\gh.zip"
Invoke-WebRequest "https://github.com/cli/cli/releases/download/v$versao/gh_${versao}_windows_amd64.zip" -OutFile $zip
Expand-Archive $zip -DestinationPath $destino -Force
Remove-Item $zip

$bin = "$destino\bin"
$path = [Environment]::GetEnvironmentVariable("Path", "User")
if (($path -split ';') -notcontains $bin) {
    [Environment]::SetEnvironmentVariable("Path", "$path;$bin", "User")
}
```

Cierra y vuelve a abrir la terminal (o VS Code por completo) y ejecuta:

```powershell
gh --version
gh auth login     # GitHub.com -> HTTPS -> Login with a web browser
```

Para actualizar después, ejecuta el mismo bloque con la versión nueva. Sin `gh`, todo el flujo de la
sección 4 también funciona desde el sitio de GitHub.

En VS Code, desactiva la activación automática del venv (`settings.json` del usuario). Genera un
aviso de seguridad en cada terminal y el proyecto no la necesita porque todo se ejecuta mediante
`uv run`:

```json
"python.terminal.activateEnvironment": false
```

### 2.2 Clonar e instalar

```powershell
git clone https://github.com/ERMInc/Br-Automation.git
cd Br-automation

uv sync --group dev --group test
```

> **Siempre con ambos grupos.** `uv sync` sin argumentos **desinstala** el grupo `test`, y las
> pruebas que dependen de él pasan a **omitirse en silencio**: ves todo en verde sin haber probado.

### 2.3 Activar los hooks (el paso que todos olvidan)

Sin esto, ninguna barrera local se ejecuta y solo descubres el error en CI, después del push:

```powershell
pre-commit install
pre-commit install --hook-type pre-push
```

Para comprobarlo, la carpeta `.git/hooks/` debe contener los archivos `pre-commit` y `pre-push`
(sin `.sample` en el nombre).

### 2.4 Variables de entorno

```powershell
Copy-Item .env.sample .env
```

Completa solo lo que necesita tu tarea. Para la mayor parte del trabajo, `.env` puede quedar
**vacío**: las pruebas rutinarias no usan credenciales.

### 2.5 Comprobar que todo funciona

```powershell
uv run dev check --no-mypy
uv run dev test -q -m "not real_api and not azure_sql"
```

Ambos deben terminar sin fallos. El primero comprueba manifiestos y límites; el segundo ejecuta toda
la suite más la paridad (unos minutos). Las pruebas omitidas (`skipped`) son normales: son las que
requieren Fabric o un servicio real.

---

## 3. El mapa del repositorio en 2 minutos

El repositorio es un **monolito modular**: varias unidades Python (y una web) en un solo lugar, cada
una con límites impuestos por un gate. Para ver el mapa haciendo clic en las carpetas, abre en el
navegador la guía visual
[docs/onboarding/br-automation-por-dentro.html](docs/onboarding/br-automation-por-dentro.html)
(GitHub no muestra HTML: abre el archivo de tu clon). La clase completa, en texto:
[docs/onboarding/arquitetura-monorepo.md](docs/onboarding/arquitetura-monorepo.md).

| Carpeta | Qué contiene | Ejemplo |
|---|---|---|
| `apps/` | las **apps**: lo que se ejecuta realmente. Solo la app lee el entorno y construye adapters | `apps/field-automation/field-sync-job/` (el job de Fabric y los notebooks) |
| `products/` | la regla de negocio de un producto | `products/field-automation/` |
| `libs/` | librerías compartidas: `platform`, `integrations`, `capabilities`, `domains`, `web` | `libs/integrations/arcgis/` |
| `tooling/` | la herramienta `uv run dev ...` | |
| `deploy/fabric/` | lo que va a Fabric: instalador por BOM, publicación, validación | `bom_install.py` |
| `.releases/` | el manifiesto versionado de cada release de app (versiones, sin hash) | |
| `tests/` | la suite central (arquitectura, paridad, pruebas unitarias antiguas) | |
| `docs/` | arquitectura, decisiones (ADR), base de conocimiento | `docs/kb/decisoes/` |

Cada unidad tiene un **`unit.yaml`**: el manifiesto con `id`, `kind`, `owners` y `depends_on`. De él
salen los límites, CODEOWNERS y el conjunto de dependencias de cada release. **Una unidad solo puede
importar lo que declara en `depends_on`.**

¿Dónde poner un archivo nuevo? Usa el árbol de decisión de la sección 4.4 de la
[clase de arquitectura](docs/onboarding/arquitetura-monorepo.md#44-el-árbol-de-decisión-dónde-pongo-este-archivo).

---

## 4. Del problema al merge: el flujo completo

```text
1. Issue        qué hacer, en qué unidad, con criterio de aceptación
2. Rama         sale de origin/main, con el número de la issue en el nombre
3. Código       pequeño, con prueba, dentro de la unidad correcta
4. Commit       Conventional Commits; se ejecutan los hooks de pre-commit
5. Push         se ejecutan los hooks de pre-push (mypy, pruebas)
6. PR draft     se ejecuta CI; todavía no se solicita revisión a nadie
7. Ready        CI verde -> "Ready for review"; CODEOWNERS llama al revisor
8. Revisión     ajustes en commits nuevos en la misma rama
9. Squash merge la rama desaparece, la issue se cierra automáticamente
10. Release     solo cuando el código necesita llegar a Fabric (sección 8)
```

### 4.0 Las ramas y dónde se ejecuta CI

**Solo existe una rama permanente: `main`.** Todo lo demás son ramas de trabajo de corta duración,
que nacen de `origin/main` y desaparecen en el squash merge. **No existen `develop` ni `testing`**
(el modelo antiguo se retiró con la [decisión 009](docs/kb/decisoes/009-trunk-based-e-release-por-app.md)).
Si todavía ves esas ramas en GitHub, su retirada no ha terminado: no crees ramas a partir de ellas
ni abras PR hacia ellas. La lista de comprobación de la retirada está en
[docs/branch-strategy.md](docs/branch-strategy.md#transición-del-flujo-antiguo-retirar-develop-y-testing).

| Rama | Quién la crea | Duración | Adónde va |
|---|---|---|---|
| `main` | ya existe | permanente, protegida | nadie hace push en ella |
| `feat/<issue>-<resumo>`, `fix/...`, `chore/...`, `docs/...` | tú | días, no semanas | PR a `main` |
| `chore/release-<app>` | quien hace el release | horas | PR a `main` (sección 8) |
| `arquivo/...` | la plataforma | permanente, solo lectura | a ningún lugar: es historial |

**Dónde se ejecuta CI:**

- **En cada PR a `main`, incluidos los draft**, en cada push a la rama del PR. Así es como pruebas:
  abre el PR en draft desde el primer push.
- **En la pestaña Actions -> CI -> Run workflow**, en una rama sin PR, si es necesario.
- **Nunca en un push sin PR.** Una rama enviada sin PR no ejecuta nada.
- `release.yml` se ejecuta automáticamente cuando un PR de release entra en `main`.

**Una rama de larga duración es el riesgo principal del modelo.** Sin `develop` de por medio, el PR
va directamente a la base de todos. Si tu rama supera una semana o unas 400 líneas, divídela en PR
más pequeños.

### 4.1 Abrir la issue

**Todo trabajo comienza con una issue**, incluso una corrección pequeña: ella define qué significa
«terminado».

1. En GitHub, pestaña **Issues** -> **New issue**. Elige la plantilla:
   - **Tarefa**: feature, refactorización, documentación, chore;
   - **Relato de bug**: algo que funcionaba y dejó de hacerlo;
   - **Dúvida**: no abras una issue, sigue [SUPPORT.md](SUPPORT.md);
   - **Seguridad o secreto filtrado**: **nunca** una issue, sigue [SECURITY.md](SECURITY.md).
2. Completa **todos** los campos obligatorios:
   - **Unidade**: el `id` del `unit.yaml` que modifica la tarea. Si tienes dudas, marca «nao sei»
     y pregunta antes de empezar.
   - **Tipo**: `feat`, `fix`, `chore` o `docs`.
   - **Objetivo**, **Escopo** (dentro y fuera) y **Critérios de aceite**: frases que se puedan
     comprobar con sí o no.
3. **Título** breve y en imperativo, sin prefijo: «Permitir workflow sem e-mail», no
   «feat: workflow».
4. **Labels**: la plantilla Tarefa **no** aplica etiquetas automáticamente. Aplícalas en la barra lateral:
   - `tipo:feat`, `tipo:fix`, `tipo:chore` o `tipo:docs`;
   - `unidade:<id>` (la misma del campo Unidade);
   - `produto:field-automation`, si es del producto de campo.
5. **Regla de tamaño: una issue, un PR, una unidad.** Si la tarea modifica dos unidades (una
   librería y la app, por ejemplo), divídela en dos issues. La excepción es cuando el cambio debe
   entrar junto para que nada se rompa por el camino; en ese caso, indícalo en la issue.
6. **Lista para empezar** cuando hay objetivo claro, unidad definida, criterio de aceptación
   verificable y nadie más trabajando en ella. Asígnate la issue (**Assignees**) antes de crear la rama.

Por línea de comandos, lo mismo:

```powershell
gh issue create --title "Permitir workflow sem e-mail" --label "tipo:feat,unidade:field-automation,produto:field-automation"
```

(`gh` abre el editor para el cuerpo; copia los campos de la plantilla Tarefa).

### 4.2 Crear la rama

La rama **siempre** sale de `origin/main` (la del servidor), nunca de tu `main` local, que puede
estar desactualizada. Nombre: `<tipo>/<numero-da-issue>-<resumo-curto>`.

La forma recomendada, que ya vincula la rama a la issue:

```powershell
gh issue develop 123 --name feat/123-workflow-sem-email --base main --checkout
```

Sin `gh`:

```powershell
git fetch origin
git switch -c feat/123-workflow-sem-email origin/main
```

Tipos de rama: `feat/`, `fix/`, `chore/`, `docs/`. No trabajes con `main` seleccionada; el hook
`no-commit-to-protected-branch` rechaza el commit si lo intentas.

### 4.3 Desarrollar

- **Permanece dentro de la unidad de la issue.** ¿Necesitas modificar otra? Detente y pregunta:
  probablemente sea otra issue.
- **Respeta las capas** (sección 11). El gate rechaza imports prohibidos, pero es más barato
  acertar a la primera.
- **Escribe la prueba al mismo tiempo.** La corrección de un bug comienza por una prueba que falla
  mostrando el bug.
- **PR pequeño.** Lo ideal es que alguien lo revise en 20 minutos. El trabajo grande entra en partes,
  desactivado en la app o detrás de una configuración, hasta completarse.
- **¿Cambiaste `src/` de una librería, producto o app?** Lee la sección 7 antes de abrir el PR:
  quizá sea necesario incrementar la versión.

### 4.4 Hacer commit

Formato [Conventional Commits](docs/template-ia/git/commit-conventions.md), en portugués y en
imperativo. El **alcance** es el `id` de la unidad (o `notebooks`, `fabric`, `ci`, `docs`):

```text
feat(field-automation): permite workflow sem saida de e-mail
fix(arcgis): repete a consulta quando o token expira no meio da pagina
test(incremental-processing): cobre o checkpoint com CAS concorrente
docs: explica o fluxo de issue no CONTRIBUTING
chore(release): field-sync-job 0.2.34
```

| Tipo | Cuándo |
|---|---|
| `feat` | comportamiento nuevo |
| `fix` | corrige un comportamiento incorrecto |
| `refactor` | cambia la estructura sin cambiar el comportamiento |
| `test` | solo pruebas |
| `docs` | solo documentación |
| `chore` | versión, dependencia, herramientas |
| `ci` | workflows de GitHub |

Cuerpo del commit: **el porqué**, no el qué (el diff ya muestra el qué). Ninguna línea de IA al final.

```powershell
git add <arquivos>
git commit
```

Los hooks de pre-commit se ejecutan ahora (sección 5.1). Si uno **corrige** un archivo (espacios al
final de línea, isort, black), el commit falla deliberadamente: comprueba qué cambió, ejecuta
`git add` otra vez y vuelve a hacer commit.

### 4.5 Validar antes del push

```powershell
uv run dev affected                                        # lo que afecta tu rama
uv run dev test --affected -q -m "not real_api and not azure_sql"
uv run dev check                                           # manifiesto, versiones, límites y mypy
```

### 4.6 Push y PR en draft

```powershell
git push -u origin feat/123-workflow-sem-email
```

**Qué ocurre al hacer `git push`:** antes de enviar nada a GitHub, Git ejecuta los hooks de pre-push
**en tu máquina** (mypy, validación del despliegue y pruebas; tarda unos minutos y la terminal parece
detenida mientras tanto). Los hooks de pre-push solo verifican: las correcciones automáticas de
espacios, finales de línea, Black e isort se ejecutan en pre-commit, para que un push después de
rebase no reescriba archivos históricos de la rama.

```text
git push
   |
   v
hooks de pre-push en tu máquina
   |-- ¿falló alguno?    -> el push se CANCELA, no se envía nada a GitHub.
   |                       Corrige, haz commit y ejecuta git push de nuevo.
   |-- ¿pasaron todos?   -> los commits se envían a GitHub.
```

Lo que se ejecuta en cada hook está en la sección 5.2. Solo existen si completaste la sección 2.3;
sin ella, el push sale sin comprobación y el error solo aparece en CI.

**Después del push, abre el PR.** El push solo envía el código; CI de GitHub empieza cuando existe el PR:

```powershell
gh pr create --base main --draft --fill
```

O desde el sitio: **Compare & pull request** -> flecha del botón -> **Create draft pull request**.

En el PR:

1. **Título** en Conventional Commits, porque se convierte en el mensaje del commit en `main`:
   `feat(field-automation): permite workflow sem saida de e-mail`.
2. **Descripción**: completa la plantilla. Las secciones que realmente importan aquí:
   - **Resumo** y **Escopo** (dentro y fuera);
   - **Uso de IA**: marca y responde las preguntas por escrito, si se usó (sección 4.9);
   - **Testes executados**, con el comando que ejecutaste;
   - **Build, deploy e rollback**, si el cambio va a Fabric (sección 8);
   - la línea `Closes #123`, que cierra la issue al hacer merge.
   Los elementos de la plantilla que no se aplican a este repositorio (Harness, Security Champion,
   métricas) pueden quedar sin marcar: escribe «não se aplica».
3. Espera a que **`CI OK`** esté en verde. El draft es la pista libre: haz push tantas veces como
   necesites.

### 4.7 Pedir revisión y responder

1. CI verde -> **autorrevisión** -> **Ready for review**. En la autorrevisión, lee todo el diff en
   la pestaña **Files changed** de GitHub (no en el editor) y comenta tú mismo los fragmentos que te
   parecerían extraños en un PR ajeno. Después GitHub solicita automáticamente a los responsables de
   CODEOWNERS (sección 6).
2. El revisor comenta. Responde **con commits nuevos en la misma rama**, nunca con una rama nueva.
3. **Cada push nuevo invalida la aprobación anterior** (regla del ruleset), y quien hizo el último
   push no puede aprobar. Después de ajustar, pide de nuevo la revisión (botón de reciclaje junto al
   nombre del revisor).
4. ¿`main` avanzó y hay un conflicto? Actualiza **tu** rama:

   ```powershell
   git fetch origin
   git rebase origin/main
   # resuelve los conflictos, git add, git rebase --continue
   git push --force-with-lease
   ```

   `--force-with-lease` solo en **tu** rama de trabajo. En `main` el servidor rechaza cualquier
   force-push.

### 4.8 Merge y después

- El merge es **solo squash**. Hace clic el autor, después de la aprobación y de que `CI OK` esté en verde.
- La rama remota se elimina automáticamente y la issue se cierra mediante `Closes #123`.
- En tu máquina: `git fetch --prune` y elimina la rama local (`git branch -d <nome>`).
- El merge **no** publica nada en Fabric. Publicar es un release (sección 8).

### 4.9 Revisión de código generado por IA

La lista de comprobación de la plantilla del PR resume todo el proceso y sigue vigente. Esta sección
explica lo que hay detrás de los puntos de IA: los errores que la IA comete con más frecuencia y que
CI **no** detecta. Es válida para el autor (en la autorrevisión) y para el revisor.

**En qué no gastar tiempo de revisión:** formato, lint, tipos, límites entre unidades, ejecución de
pruebas, bandit y pip-audit. Los hooks y `CI OK` ya lo cubren (sección 5).

**Qué revisar, por orden de prioridad:**

1. **Una prueba que no prueba nada.** Es lo más peligroso porque CI queda en verde. Desconfía de:
   - una prueba **existente** modificada en el mismo PR que el código (la IA tiende a ajustar la
     prueba hasta que pase, en vez de corregir el código);
   - un `assert` debilitado o sustituido por «no hubo error»;
   - `skip`, `xfail` o un cambio de marcador sin explicación;
   - un mock que solo se comprueba a sí mismo (la prueba llama al mock y verifica que fue llamado).

   Prueba práctica: rompe el código a propósito y ejecuta la prueba. Debe fallar.
2. **Algo plausible que no existe o no funciona en el entorno real.** Una función, parámetro, flag o
   comportamiento de una biblioteca que parece correcto y no lo es. Caso real de este repositorio:
   `%pip install {lista}` funciona en el notebook Python de Fabric y **no** en el kernel PySpark,
   que recibe el texto `{lista}` literalmente. Todo lo que se ejecuta fuera de pytest (Fabric,
   ArcGIS, correo, Azure) necesita evidencia de ejecución real o enlace a documentación oficial.
3. **Barrera debilitada.** La IA elimina obstáculos para «hacerlo funcionar». Cada elemento
   siguiente exige justificación escrita en el PR:
   - `# noqa`, `# type: ignore`, `# nosec`;
   - `except Exception:` amplio, `pass` en un bloque de error, fallback silencioso;
   - validación eliminada;
   - cambio en `.github/`, `.pre-commit-config.yaml`, `CODEOWNERS`, `unit.yaml` o `tooling/`.
4. **Atajo en el flujo.** La IA conoce el camino corto y lo usa. Caso real: incrementar la versión
   de la app con `dev bump` en vez de `dev release` (sección 7.3), y wheels con la misma versión y
   contenido diferente llegando a Fabric. Pregunta del revisor: «¿esto siguió este CONTRIBUTING o
   tomó un atajo?».
5. **Efecto secundario fuera del repositorio.** Escribir en ArcGIS, enviar correo, borrar datos,
   modificar un checkpoint, llamar a una API con credenciales, registrar datos personales o secretos.
   Para la IA es una línea cualquiera; para el negocio es la más costosa. Lee cada llamada con calma.
6. **Afirmación sin pruebas.** En la descripción del PR, documentación o comentario: «pruebas
   pasando», «el gate protege», «compatible con producción». Caso real: la documentación decía que
   el gate de versión estaba activo y estaba inerte (sección 13). Cada afirmación de que algo
   funciona va acompañada del comando ejecutado y su salida.
7. **Alcance y reinvención.** Archivo que la issue no pide, refactorización innecesaria, helper
   nuevo cuando ya existe uno parecido, dependencia nueva.

**Tamaño del PR (recomendación, no bloqueo):** apunta a **unas 400 líneas** modificadas de código
escrito (a mano o por IA). Los archivos generados (`uv.lock`, `CODEOWNERS`, wheels, salidas de
`uv run dev gen`) no cuentan. Por encima de eso, prefiere dividir en PR más pequeños; si no tiene
sentido dividir, explica por qué en la descripción. Un diff grande generado por IA no se revisa de
verdad, solo se hojea.

**La revisión por IA complementa, no sustituye.** Ejecutar una revisión automática antes de abrir
el PR ayuda a detectar errores simples, pero la aprobación del CODEOWNER es humana y obligatoria.
El revisor puede pedir «ejecuta esto y pega la salida» en cualquier momento, y «lo escribió la IA»
no responde a «¿por qué está esto aquí?».

---

## 5. Las barreras: qué te bloquea, dónde y cómo resolverlo

Son cinco capas. Cada una tiene un motivo real: casi todas nacieron de un incidente.

```text
pre-commit (cada commit)  ->  pre-push (cada push)  ->  CI "CI OK" (cada PR)
      ->  ruleset de GitHub (merge en main)  ->  release.yml + instalador de Fabric (despliegue)
```

### 5.1 Hooks de pre-commit (en `git commit`)

| Hook | Qué bloquea | Cómo resolverlo |
|---|---|---|
| `no-commit-to-protected-branch` | commit con `main` seleccionada | `git switch -c feat/...` y haz commit allí |
| `trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending` | espacio al final, falta de salto de línea, CRLF | se corrigen solos: `git add` y vuelve a hacer commit |
| `check-yaml`, `check-json` | YAML/JSON incorrecto | corrige la sintaxis |
| `check-added-large-files` | archivo de más de 500 KB | no versiones un binario grande (hoja de cálculo, PDF, dump) |
| `check-merge-conflict`, `check-case-conflict` | marcador de conflicto olvidado, nombres que solo difieren en mayúsculas | resuelve el conflicto / renombra |
| `black`, `isort` | formato y orden de imports | se corrigen solos: `git add` y vuelve a hacer commit |
| `flake8` (con `flake8-docstrings`) | estilo y docstring | corrige lo que indique |
| `validate-deployment-structure` | estructura de despliegue de Fabric rota | lee el mensaje; afecta a `deploy/` o a un notebook |
| `dev-check` | `unit.yaml` inválido, `.importlinter`/CODEOWNERS desactualizados, import prohibido entre unidades, **versión no incrementada** | el mensaje incluye el comando (`uv run dev gen` o `uv run dev bump <unidade> patch`) |
| `check-workflow-json` | JSON de workflow fuera del schema | corrige el JSON |

### 5.2 Hooks de pre-push (en `git push`)

| Hook | Qué bloquea |
|---|---|
| `no-commit-to-protected-branch` | push a `main` |
| `validate-deployment-runtime` | imports y `dry_run` del despliegue de Fabric |
| `mypy` (`uv run dev check`) | error de tipo |
| `pytest-unit` | prueba fallida |

### 5.3 CI (en el PR): una sola comprobación, `CI OK`

`.github/workflows/ci.yml` tiene varios jobs y el ruleset exige **uno**: `CI OK`, que solo queda en
verde si todos los demás pasan.

| Job | Qué comprueba |
|---|---|
| Lint | `isort`, `flake8` y `mypy` |
| Manifiesto y límites | `uv run dev check --no-mypy` |
| Unidades afectadas + pruebas | las pruebas de las unidades que toca la rama, más sus consumidores, en Python 3.13 (3.14 es informativo) |
| Paridad | el comportamiento del job sigue siendo igual al anterior a la refactorización |
| Frontend | `pnpm build` y `pnpm test`, si se modificó la parte web |
| Seguridad | `bandit` (bloquea), búsqueda de credenciales de ArcGIS en el código (bloquea), `pip-audit` (informativo) |
| Estructura de Fabric | `deploy/fabric/validate_structure.py` |
| Workflows | JSON de workflow frente al schema |
| Build de los wheels | los wheels salen con `Metadata-Version: 2.4`, que Fabric acepta |

> **Hoy el hook y CI no son idénticos.** `black` y `flake8-docstrings` se ejecutan **solo** en el
> hook (CI no tiene `black` y ejecuta `flake8` sin el plugin). `bandit` y `pip-audit` se ejecutan
> **solo** en CI. Si CI rechaza algo que el hook dejó pasar, la corrección es la misma: ejecuta la
> herramienta que indica CI. El motivo de cada diferencia está en
> [docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md](docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md).

### 5.4 Ruleset de GitHub (en el merge)

Configurado por `scripts/setup-rulesets.sh` (detalles en
[docs/branch-strategy.md](docs/branch-strategy.md#lista-de-comprobación-para-un-repositorio-nuevo)).
En `main`:

- push directo, force-push y eliminación: **rechazados** en el servidor;
- merge solo mediante **PR**, solo **squash**, historial lineal;
- exige **`CI OK`** en verde;
- exige **1 aprobación de CODEOWNER** (sección 6);
- **un push nuevo invalida la aprobación** anterior;
- **quien hizo el último push no puede aprobar**;
- **nadie** en la lista de bypass, ni siquiera el administrador.

En las etiquetas `*@*` (release): solo GitHub Actions las crea, mueve o elimina.

### 5.5 Release e instalación en Fabric (en el despliegue)

- CI del PR construye los wheels **una vez**, en Linux. `release.yml` no construye nada: **promueve**
  ese artefacto después de comprobar que corresponde al árbol de archivos que entró en `main` y que
  cada wheel coincide con el BOM. Solo entonces crea la etiqueta y el GitHub Release.
- El notebook en Fabric instala mediante el BOM y **se detiene** (`PARE: ...`) si falta un wheel o
  alguno tiene un sha256 diferente. Un wheel suelto subido a mano no entra.

---

## 6. CODEOWNERS: quién puede aprobar qué

### 6.1 Cómo funciona

- El archivo [.github/CODEOWNERS](.github/CODEOWNERS) indica quién es responsable de cada carpeta.
  Se **genera** por `uv run dev gen` a partir del campo `owners` de cada `unit.yaml` y de
  [tooling/repo.yaml](tooling/repo.yaml). **Nunca lo edites a mano**: `dev check` rechaza un
  CODEOWNERS que no coincide con el generado.
- Cuando un PR toca una carpeta, GitHub solicita la revisión de sus responsables. El ruleset exige
  la aprobación de **al menos uno**.
- **Los propios `unit.yaml` y las herramientas son de la plataforma** (`platform_owners` en
  `tooling/repo.yaml`): `.github/`, `tooling/`, `deploy/`, `scripts/`, `.releases/`,
  `pyproject.toml`, `uv.lock`, `.pre-commit-config.yaml`, `.importlinter`. Esto impide que alguien
  se declare responsable de una unidad y apruebe su propio PR
  ([ADR 012](docs/kb/decisoes/012-manifesto-unit-yaml.md)).

### 6.2 Qué significa para quien no es responsable

- **Puedes** crear una rama, hacer commits, abrir un PR y modificar cualquier archivo **en tu rama**.
  El gate no impide editar; impide **entrar en `main`** sin aprobación.
- **No puedes** hacer merge sin la aprobación de un responsable de la carpeta que tocaste, ni con
  CI en rojo, ni mediante push directo.
- **Nadie aprueba su propio PR** (regla de GitHub), y quien hizo push del último commit tampoco
  aprueba el PR en el que hizo push.

### 6.3 Situación actual

Los tres responsables (`@moura-erm`, `@samuel-matos-erm`, `@Yuri-Stavel`) son responsables de
**todo**. En la práctica, cualquier PR necesita la aprobación de uno de ellos. Cuando crezca el
equipo, cada unidad puede tener sus propios responsables:

1. abre una issue `chore` para la plataforma;
2. en el PR, edita `owners` del `unit.yaml` de la unidad y ejecuta `uv run dev gen`;
3. haz commit del `unit.yaml` **y** del CODEOWNERS regenerado. Como `unit.yaml` pertenece a la
   plataforma, uno de sus responsables debe aprobar.

Un nuevo responsable debe ser **colaborador** del repositorio. GitHub ignora **sin aviso** a un
usuario con nombre incorrecto en `owners`. Después de cambiarlo, abre un PR de prueba y comprueba que
GitHub solicitó al responsable correcto.

---

## 7. Versionado

### 7.1 Cada unidad tiene su versión

La versión de cada librería, producto y app está en su `pyproject.toml`. Modificar una unidad
incrementa **solo su versión** ([ADR 002](docs/kb/decisoes/002-versionamento-independente-por-pacote.md)).

```powershell
uv run dev version                          # versión de cada unidad
uv run dev bump arcgis patch                # 0.2.0 -> 0.2.1, solo ella
```

### 7.2 Cuándo incrementar la versión (regla del equipo)

Todas las unidades siguen en `0.x`. La regla:

| Parte | Cuándo | Ejemplo |
|---|---|---|
| `patch` (0.2.0 -> 0.2.1) | corrección o ajuste interno, sin cambiar lo que importan otras unidades | corregir el parsing de fecha |
| `minor` (0.2.0 -> 0.3.0) | función, clase o adapter nuevo, **o** cambio en lo que importan otras unidades (en `0.x`, un cambio incompatible también es `minor`) | adapter Spark nuevo; parámetro obligatorio nuevo |
| `major` (0.x -> 1.0.0) | solo por decisión registrada en una ADR | estabilizar la API pública |

**Cuándo es obligatorio:** siempre que cambie `src/` de una unidad que va a Fabric desde el último
release. Las pruebas, el README y `unit.yaml` no cuentan: no cambian lo que instala Fabric.

**Por qué es obligatorio:** Fabric decide qué instalar por el **número**. El mismo número con otro
contenido ya hizo caer producción (2026-09-01, `ImportError`): Fabric conservó el wheel antiguo.

**En qué PR:** el bump va **en el mismo PR** que el cambio de código.

### 7.3 La app solo incrementa su versión en el release

La versión de la **app** (`field-sync-job`) **no** se incrementa con `dev bump`. Se incrementa en
`uv run dev release`, que primero prueba que todo el conjunto funciona (sección 8).

### 7.4 Dependencias

- Entre unidades: **sin versión fijada** (`"davbr-arcgis"`, nunca `"davbr-arcgis==0.2.0"`).
- De terceros: en **rangos** (`"requests>=2,<3"`). El bloqueo real es `uv.lock`, único para todo el
  repositorio.
- Dependencia nueva: `uv add --package <distribuição> "<pacote>>=X,<Y"`. Haz commit de
  `pyproject.toml` y `uv.lock` juntos y justifícalo en el PR. Si debe ir a Fabric y no existe allí,
  tiene que entrar en `terceiros` de [deploy/fabric/apps.yaml](deploy/fabric/apps.yaml) (como
  `reportlab`); pregunta antes.

---

## 8. Análisis para despliegue y release

Un merge en `main` no cambia nada en Fabric. Para que el código llegue allí, alguien hace un
**release**. Esta sección es el procedimiento para quien lo hace.

### 8.1 ¿Necesita release?

Sí, si el PR cambió **cualquiera** de estos:

- `src/` de una unidad del conjunto de dependencias de la app (véase `depends_on` del `unit.yaml` de la app);
- un notebook en `apps/field-automation/field-sync-job/notebooks/`;
- `deploy/fabric/` (el instalador va a Built-in).

Un cambio solo en pruebas, documentación o CI no necesita release.

### 8.2 Antes del release: las preguntas del análisis

Responde por escrito en la sección «Build, deploy e rollback» del PR de release:

| Pregunta | Si la respuesta es sí |
|---|---|
| ¿Cambia el schema de alguna tabla Delta (columna nueva, tipo nuevo)? | plan de migración y de vuelta, **antes** del release; habla con la plataforma |
| ¿Cambia una variable de entorno o secreto de Key Vault? | actualiza el notebook y `.env.sample`, y avisa a quien opera |
| ¿Cambia un notebook? | vuelve a importarlo en Fabric (el notebook no viene en el wheel) |
| ¿Cambia un workflow JSON o una plantilla? | comprueba con `scripts/validate_workflows.py` y en el dry-run |
| ¿Cambia el correo o el destinatario? | ejecuta con `DRY_RUN = True` y comprueba antes el destinatario |
| ¿Necesita un tercero nuevo en Fabric? | `deploy/fabric/apps.yaml` y el wheel en Built-in |
| ¿Se puede volver atrás? | escribe el plan de vuelta: qué versión, qué archivos |

### 8.3 El release, paso a paso

```powershell
git fetch origin
git switch -c chore/release-field-sync-job origin/main

uv run dev check                                       # ¿todo al día? (versiones, límites, mypy)
uv run dev release field-sync-job patch --dry-run      # muestra las dependencias y lo que cambió desde el último release
```

Lee la salida del dry-run: la lista de unidades con versión nueva debe coincidir con lo que entró
desde el último release. Una unidad con código nuevo y el **mismo** número es un bug: incrementa
su versión con `dev bump`.

```powershell
uv run dev release field-sync-job patch
```

Ejecuta, en orden: las pruebas del conjunto de dependencias y la paridad; el gate de versión y límites;
el bump de la app; un ensayo del build en `dist/field-sync-job/`; la escritura de
`.releases/field-sync-job.json` (el manifiesto: la app, la versión y la versión de cada unidad,
**sin sha256**). Si falla cualquier etapa, se detiene todo.

> El build local es solo un ensayo: si falla, CI fallaría. **El paquete oficial es el que CI del
> PR construye en Linux.** Por eso el hash no va a git: el wheel hecho en Windows tiene un sha256
> diferente al hecho en Linux, y ninguno de los dos es el que importa después del merge.

> `dev release` ejecuta las pruebas **sin** el filtro de marcador. Ejecútalo con `.env` sin
> credenciales reales de ArcGIS o Azure SQL para no disparar una prueba autenticada.

Después:

1. Commit `chore(release): field-sync-job X.Y.Z` con el `pyproject.toml` de la app, `uv.lock` y
   `.releases/field-sync-job.json`. Abre el PR como en la sección 4.
2. En CI del PR, el job **Build de los wheels** construye y guarda los wheels (`release-candidate-<árvore>`).
   Como el PR cambia el manifiesto, el mismo job **simula la promoción**: encuentra el artefacto,
   lo descarga, comprueba cada wheel frente al BOM y el BOM frente al manifiesto, y prepara la
   publicación sin crear nada. Si falla, el error aparece **en el PR**, antes del merge.
3. **Antes del merge, comprueba que CI se ejecutó sobre la `main` actual.** El release solo publica
   el contenido probado exactamente: si `main` avanzó después de CI, no encuentra el artefacto y
   falla. CI avisa de esto en un PR de release; si aparece el aviso, actualiza la rama y ejecuta CI
   de nuevo.
4. En el merge, `release.yml` solo promueve (`scripts/release_promote.py`): encuentra el artefacto
   por el árbol del commit, lo comprueba y crea juntos la etiqueta `field-sync-job@X.Y.Z` y el GitHub Release.
5. Homologación y producción: sección 9. No hay un job de entorno: la publicación y el smoke son manuales.

Si un release falla **antes** de crear la etiqueta (por ejemplo, sin artefacto), el número no se
publicó y el camino es un nuevo `uv run dev release` con la versión siguiente, en un PR nuevo.

### 8.4 Promoción y vuelta atrás

- **El mismo artefacto** en homologación y producción. Nunca generes otro build para producción.
- **Producción solo después de que homologación pase** el procedimiento de
  [validacao-e-substituicao.md](products/field-automation/docs/validacao-e-substituicao.md).
- **Plan de vuelta:** volver a publicar en Built-in los archivos del release anterior (están en el
  GitHub Release de la etiqueta anterior) y volver a importar los notebooks de esa etiqueta.

---

## 9. Operación en Microsoft Fabric

### 9.1 El entorno

- **Notebooks en kernel PySpark, Spark Runtime 2.0** (Python 3.13). El notebook «Python puro» de
  Fabric solo llega a Python 3.12 y **no** instala nuestras unidades, que exigen 3.13
  ([nota](docs/kb/notebook-python-do-fabric.md), [ADR 010](docs/kb/decisoes/010-python-3-13-e-lock-unico.md)).
- El motor de las tablas viene de `FABRIC_ENGINE` (`spark` en los notebooks PySpark).
- **Nunca dejes dos jobs programados al mismo tiempo** sobre el mismo Lakehouse (por ejemplo, el
  job Spark y el antiguo en un notebook Python).

### 9.2 Qué va en Built-in de cada notebook

En *Resources -> Built-in*, de **cada** notebook que importa la app (job, panel, vigilante, smoke,
setup):

- todos los archivos de `dist/field-sync-job/` (o del GitHub Release): los wheels,
  `field-sync-job.bom.json` y `bom_install.py`;
- `reportlab-*.whl`, que no sale del build y debe permanecer allí.

Elimina las versiones antiguas de **nuestros** wheels; no elimines `reportlab`. El comando
`python deploy/fabric/publish.py plan|sync` hace ese cálculo en una carpeta espejo
([deploy/fabric/README.md](deploy/fabric/README.md)).

### 9.3 Ejecutar un notebook después de cambiar wheels

1. **Detén la sesión** (el módulo antiguo queda en memoria; reinstalar no lo cambia).
2. Ejecuta desde el principio. La celda de instalación imprime la versión de la app y la lista de
   wheels. Comprueba el número.
3. Los notebooks PySpark instalan con `pip_install` (de `bom_install.py`). **No** lo cambies por
   `%pip install {lista}`: en el kernel PySpark `%pip` no expande variables. Hay una prueba para ello.
4. El job empieza en `DRY_RUN = True`. Cambia a `False` solo después de comprobar la salida.

### 9.4 Los notebooks

| Carpeta | Para qué |
|---|---|
| `jobs/` | el job programado (`field_sync_job.ipynb`, PySpark) |
| `setup/` | preparar el Lakehouse y validar el entorno, una vez por workspace |
| `smoke/` | validar el entorno antes de programar el job |
| `maintenance/` | panel para pausar un survey de forma segura y el vigilante que avisa de una ventana olvidada ([README](apps/field-automation/field-sync-job/notebooks/maintenance/README.md)) |
| `diagnostics/`, `validacao/` | investigación y mediciones puntuales |

El procedimiento completo de homologación y sustitución en producción, con lo que se espera de
cada salida:
[products/field-automation/docs/validacao-e-substituicao.md](products/field-automation/docs/validacao-e-substituicao.md).

---

## 10. Pruebas

```powershell
# Rutina: solo lo que afecta la rama, sin pruebas autenticadas
uv run dev test --affected -q -m "not real_api and not azure_sql"

# La suite completa, más la paridad
uv run dev test -q -m "not real_api and not azure_sql"

# Un archivo
uv run pytest caminho/do/test_coisa.py -v
```

| Marcador | Qué es | ¿Se ejecuta habitualmente? |
|---|---|---|
| `real_api` | habla con ArcGIS real | **no** |
| `azure_sql` | habla con un Azure SQL de prueba | **no** |
| `fabric` | necesita PySpark/Delta de Fabric | se omite automáticamente fuera de Fabric |
| `paridade` | el job sigue comportándose como antes | sí, `dev test` lo ejecuta siempre |

Dónde poner la prueba: dentro de la unidad (`libs/.../tests/`, `products/.../tests/`,
`apps/.../tests/`). La carpeta `tests/` de la raíz es la suite central (arquitectura, paridad y
pruebas antiguas).

---

## 11. Estándares de código

### 11.1 Límites entre unidades

| Tipo | Dónde | Puede depender de |
|---|---|---|
| **platform** | `libs/platform/` | `platform` |
| **integration** | `libs/integrations/` | `platform` |
| **capability** | `libs/capabilities/` | `platform`, `capability` |
| **domain** | `libs/domains/` | `platform`, `capability`, `integration` (solo en `adapters/`) |
| **product** | `products/` | `platform`, `capability`, `integration`, `domain` |
| **app** | `apps/` | todo, salvo otra app. Es la única que lee el entorno y construye adapters |

Dentro de domain y producto, el orden de las capas es `adapters -> application -> ports -> domain`.
La capa `domain/` no importa integraciones, no lee el reloj ni el disco. `uv run dev check` rechaza
lo que se desvíe de esto. Detalles: [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

### 11.2 Generados: nunca a mano

`.importlinter` y `.github/CODEOWNERS` salen de `uv run dev gen`. ¿Cambió un `unit.yaml`? Ejecuta
`dev gen` y haz commit de ambos juntos.

### 11.3 Unidad nueva

Un proyecto Python de la misma stack **no** se convierte en un repositorio nuevo; se convierte en una
unidad aquí:

```powershell
uv run dev new <platform|integration|capability|domain|product> <id> --depends-on <ids> --dry-run
uv run dev new app <produto>/<app> --runtime <fabric-job|fastapi-api|react-web> --dry-run
```

Sin `--dry-run`, lo crea de verdad. Abre una issue antes: una unidad nueva cambia la arquitectura y
pasa por la plataforma. Plantillas: [tooling/README.md](tooling/README.md).

---

## 12. Errores comunes y cómo resolverlos

| Síntoma | Causa | Qué hacer |
|---|---|---|
| La prueba «pasa», pero debería fallar | `uv sync` sin los grupos eliminó el grupo `test` y se omitieron las pruebas | `uv sync --group dev --group test` |
| `dev check`: "o src/ mudou ... e a versao continua X" | cambió el código sin bump | `uv run dev bump <unidade> patch` (o `minor`, sección 7.2) |
| `dev check`: generados desactualizados | se modificó `unit.yaml` sin regenerar | `uv run dev gen` y haz commit |
| `dev check`: contrato roto (`BROKEN`) | import prohibido entre unidades o capas | mueve el código o declara `depends_on`; pregunta antes de modificar `unit.yaml` |
| El hook no se ejecutó en el commit | hooks no instalados | sección 2.3 |
| El commit falló después de que el hook «corrigiera» | el hook modificó el archivo | `git add` y vuelve a hacer commit |
| PR sin botón de merge | falta `CI OK` o aprobación, o el PR es draft | revisa los checks y «Ready for review» |
| Desapareció la aprobación | un push nuevo invalida la aprobación | pide de nuevo la revisión |
| Fabric: `unexpected keyword argument` o `ImportError` | Built-in tiene un wheel antiguo | comprueba las versiones en la celda de instalación; vuelve a publicar el release |
| Fabric: `PARE: o Built-in nao bate com o BOM` | falta un wheel o tiene contenido diferente | vuelve a publicar todos los archivos del mismo release juntos |
| Fabric: `Invalid requirement: '{lista}'` | `%pip` con variable en el kernel PySpark | usa `pip_install` (sección 9.3) |
| PowerShell: "executar software de fornecedor não confiável" | política `AllSigned` | sección 2.1 y la [nota de Windows](docs/kb/ambiente-local-no-windows.md) |
| `'pre-commit' is not recognized`, pero `uv tool install` dice "already installed" | la carpeta de herramientas de uv (`%USERPROFILE%\.local\bin`) no está en el PATH | `uv tool update-shell` y abre una terminal nueva |
| `winget install --id GitHub.cli` termina con `exit code: 1602` | el instalador MSI pide administrador | instala el zip portátil (sección 2.1.1) |

---

## 13. Puntos pendientes (lo que todavía no protege)

Esta sección indica dónde la protección descrita arriba **todavía no está completa**, para que nadie
confíe en un gate que no existe. Cada punto tiene un responsable en la plataforma.

1. **Gate de versión desactivado hasta el primer release nuevo.** `dev check` compara `src/` con
   el último `.releases/field-sync-job.json`. Ese archivo todavía no existe: solo está la instantánea
   antigua (`.releases/field_sync_job.json`, con los nombres de paquete anteriores a la
   refactorización). Sin él, el gate **omite la app en silencio** e imprime "Versoes em dia".
   Hasta que el primer `uv run dev release field-sync-job` entre en `main`, **comprueba el bump a
   mano** (sección 7.2).
2. **Los hooks dependen de que cada persona los instale.** Nada obliga a ejecutar
   `pre-commit install`. CI es la red de seguridad; la sección 2.3 es obligatoria para el equipo.
3. **El hook y CI todavía difieren** en `black`, `flake8-docstrings`, `bandit` y `pip-audit`
   (sección 5.3). No hay búsqueda genérica de secretos (como `gitleaks`): CI solo busca credenciales
   de ArcGIS.
4. **Ruleset: confirma que esté aplicado.** `scripts/setup-rulesets.sh` sin argumentos muestra el
   estado; en *Settings -> Rules -> Rulesets* deben aparecer `main` y `tags-de-release`, activos.
5. **La retirada de `develop` y `testing` no terminó.** Ambas todavía existen en GitHub y `develop`
   sigue en el disparador de CI. Los pasos pendientes, con los comandos, están en
   [docs/branch-strategy.md](docs/branch-strategy.md#transición-del-flujo-antiguo-retirar-develop-y-testing).
   Hasta entonces: no crees ramas a partir de ellas ni abras PR hacia ellas.
6. **La publicación en Built-in es manual** y no hay un job de homologación ni de producción en
   GitHub: la infraestructura todavía no está lista. Véase [deploy/fabric/README.md](deploy/fabric/README.md).

---

## 14. Ayuda, seguridad y base de conocimiento

- **Dudas o bloqueos:** [SUPPORT.md](SUPPORT.md). Antes de preguntar, busca en
  [docs/kb/](docs/kb/README.md) y en las [decisiones](docs/kb/decisoes/README.md).
- **Vulnerabilidad o secreto filtrado:** [SECURITY.md](SECURITY.md). **Nunca** una issue pública.
- **Convivencia:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- **¿Descubriste algo que costó encontrar** (un problema, una decisión)? Escribe la nota en la KB
  en el mismo PR, siguiendo la [regla de captura](AGENTS.md#a-regra-de-captura-da-kb). Nunca incluyas
  en una nota el valor de una variable, credencial, ID de recurso o ruta de tu máquina.

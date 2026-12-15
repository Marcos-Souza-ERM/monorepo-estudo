# Estrategia de ramas

Convención mínima que debe seguir cada proyecto nuevo creado a partir de este kit. Decisión:
[kb/decisoes/009](kb/decisoes/009-trunk-based-e-release-por-app.md) (trunk-based con release por
app), que sustituye a la [005](kb/decisoes/005-branch-sai-da-main.md).

## El modelo

- **`main`**: la **única** rama protegida. De ella sale cada rama de trabajo y a ella vuelve cada
  PR. Nadie hace push directo: el ruleset de GitHub lo rechaza en el servidor y el hook local
  (`no-commit-to-protected-branch`) lo rechaza antes de salir de la máquina.
- **Las ramas de trabajo** salen de `main` y vuelven mediante PR a `main`: `feat/<nome>`, `fix/<nome>`,
  `chore/<nome>`, `docs/<nome>`. Con issue, el nombre lleva el número: `feat/123-incremental-cas`.
- **PR pequeño.** Es la protección principal del modelo: lo que pasa por CI llega directamente a la
  base de todos. El trabajo incompleto entra en `main` desactivado en la app o detrás de una flag.
- **Merge solo por squash**, con historial lineal. El título del PR se convierte en el mensaje del
  commit en `main` (Conventional Commits, con `(#NN)` al final).
- **Release es una etiqueta por app** (`<app>@<versão>`, p. ej., `field-sync-job@1.4.0`), creada
  solo por el workflow de release (SPEC-RM-07). `dev`, `hml` y `prod` son promociones del mismo artefacto.

```bash
git fetch origin
git switch -c feat/<slug> origin/main
```

Observa `origin/main`, no la `main` local, que puede estar desactualizada. Nada de
`git switch main && git pull` antes: mantener una copia local de la rama protegida solo crea la
pregunta «¿está actualizada la mía?», y así es como alguien termina haciendo commit en ella por error.

Con una issue abierta, GitHub crea la rama ya vinculada a ella:

```bash
gh issue develop 123 --name feat/123-incremental-cas --base main
```

### El día a día

```text
1. Issue en el proyecto  con las etiquetas de producto, unidad y tipo
2. Rama                  saliendo de origin/main
3. PR en draft           CI se ejecuta; el botón de merge queda bloqueado
4. Ready for review      CODEOWNERS solicita la revisión de los responsables
5. Squash merge          "feat(incremental-processing): ... (#140)" con "Closes #123"
6. Release               etiqueta <app>@<versão> mediante el workflow de release
```

```mermaid
gitGraph
   commit id: "init"
   branch feat/a
   checkout feat/a
   commit id: "trabajo A"
   checkout main
   merge feat/a id: "squash A (#10)"
   branch fix/b
   checkout fix/b
   commit id: "trabajo B"
   checkout main
   merge fix/b id: "squash B (#11)" tag: "field-sync-job@1.4.1"
```

### El draft PR es la pista libre

Para descubrir si CI falla antes de pedir revisión, abre el PR en **draft** (mediante la flecha del
botón *"Create draft pull request"*). CI se ejecuta igual, el botón de merge queda bloqueado y nadie
recibe una solicitud de revisión. Cuando esté en verde, **"Ready for review"**.

La rama que probaste es la misma que se integrará: no existe «probé en una, subo otra». Cada persona
tiene la suya, sin competir. Por eso se retiró la antigua rama `testing`: allí, quien hacía push al
final sobrescribía lo anterior, y el resultado verde podía pertenecer a otra persona.

> **CI se ejecuta solo por el evento `pull_request`.** Es lo deseado: GitHub prueba el **resultado
> del merge** con `main`, no tu rama por sí sola. Tener también `push` en `main` haría que CI se
> ejecutara dos veces sobre el mismo código. Véase el comentario al inicio de `ci.yml`.

### Transición del flujo antiguo: retirar `develop` y `testing`

Hasta la SPEC-RM-05 el flujo era `main` + `develop`, con PR hacia `develop` y después
`develop → main`. Con trunk-based, `develop` y `testing` **dejan de existir**: ninguna rama sale
de ellas, ningún PR apunta a ellas y CI deja de escucharlas.

**Situación en 2026-11-12** (según las referencias locales): `develop` no tiene ningún commit fuera
de `main`, es decir, el paso 1 está hecho. `develop` y `testing` **todavía existen** en GitHub y
`develop` sigue en el disparador de `ci.yml`: faltan los pasos 2 a 6.

El cambio lo realiza **un responsable de la plataforma**, en un día anunciado al equipo, en este
orden. Cada paso incluye lo que debe comprobarse.

1. **`develop` no tiene nada fuera de `main`.**

   ```bash
   git fetch origin
   git rev-list --count origin/main..origin/develop     # debe dar 0
   git rev-list --count origin/main..origin/testing     # si da más de 0, decide antes qué hacer
   ```

2. **Ningún PR abierto apunta a `develop` o `testing`.** Los que existan cambian su base a `main`
   (el diff puede crecer; compruébalo).

   ```bash
   gh pr list --base develop
   gh pr list --base testing
   gh pr edit <numero> --base main                      # para cada uno
   ```

3. **Rulesets aplicados y `main` como rama predeterminada.**

   ```bash
   scripts/setup-rulesets.sh                            # muestra lo que haría
   scripts/setup-rulesets.sh --apply
   gh repo view --json defaultBranchRef --jq .defaultBranchRef.name   # debe dar main
   ```

4. **Archivar y eliminar.** El archivo conserva el historial con un nombre que nadie confunde con
   una rama de trabajo:

   ```bash
   DATA=$(date +%Y-%m-%d)
   git push origin "origin/develop:refs/heads/arquivo/develop-$DATA"
   git push origin "origin/testing:refs/heads/arquivo/testing-$DATA"
   git push origin --delete develop testing
   ```

5. **Retirar `develop` de CI**, en un PR `ci: tira a develop do gatilho do CI`, que cambia **una**
   línea de `.github/workflows/ci.yml`:

   ```yaml
   pull_request:
     branches: [main]
   ```

   El comentario sobre la transición que está justo encima se elimina también.

6. **Avisar al equipo** para limpiar las copias locales:

   ```bash
   git fetch --prune
   git branch -D develop testing                        # si existen en la máquina
   ```

   Y comprobar: `git branch -r` no debe mostrar ya `origin/develop` ni `origin/testing`.

Después del cambio, la [nota de la KB](kb/de-onde-sai-a-branch.md) y este documento pierden las
menciones a la transición en un PR `docs`.

### Dónde se ejecuta CI después del cambio

| Evento | Workflow | Qué se ejecuta |
|---|---|---|
| PR a `main` (incluido **draft**), en cada push a la rama del PR | `ci.yml` | todos los jobs, agregados en `CI OK`, sobre el **resultado del merge** con `main` |
| Botón *Run workflow* en la pestaña Actions (`workflow_dispatch`) | `ci.yml` | el mismo CI, sobre la rama elegida, sin PR |
| Merge en `main` que cambia `.releases/*.json` | `release.yml` | promueve el artefacto que construyó CI del PR (no reconstruye), comprueba los hashes y crea la etiqueta y el GitHub Release |
| Push a una rama de trabajo **sin PR** | ninguno | no se ejecuta nada: abre el PR en draft |

No existe CI en `push` a `main`, deliberadamente: el commit que entra en ella ya se probó en el PR
como resultado del merge. Y ya no existe una rama de integración intermedia: **el draft PR es el lugar
para «ver si pasa CI»**.

## Lista de comprobación para un repositorio nuevo

1. Crea el repositorio en GitHub con `main` como rama predeterminada.
2. Ejecuta `scripts/setup-rulesets.sh` (requiere [GitHub CLI](https://cli.github.com/) instalada y
   autenticada con una cuenta de administrador: `gh auth login`). Sin argumentos solo **muestra**
   lo que haría. Con `--apply`:
   - deja el repositorio solo con squash merge y elimina la rama después del merge;
   - crea el ruleset **`main`**: exige PR y el check `CI OK`, revisión de CODEOWNERS, descarta la
     aprobación cuando entra un push nuevo, exige aprobación del último push, solo squash, historial
     lineal, sin force-push ni eliminación;
   - crea el ruleset **`tags-de-release`** (`*@*`): solo GitHub Actions crea, mueve o elimina estas etiquetas.

   Es seguro volver a ejecutarlo: cada ruleset se busca por nombre y se actualiza si ya existe.
3. Configura los responsables en [`.github/CODEOWNERS`](../.github/CODEOWNERS); véase
   [Revisión de PR — CODEOWNERS](#revisión-de-pr--codeowners) abajo.
4. Abre un PR de prueba a `main` y comprueba que `CI OK` aparece como obligatorio y que la revisión
   de los responsables se solicita automáticamente.

> A diferencia de la protección clásica, el ruleset acepta el nombre del check antes de que exista.
> No es necesario esperar a que se ejecute el primer PR para marcar `CI OK`.

## La comprobación agregada y las dos trampas

`ci.yml` tiene nueve jobs, pero el ruleset exige **un** nombre: `CI OK` (job `ci-ok`). Existe para
ser la única comprobación obligatoria: en vez de nueve casillas que marcar a mano y nueve
posibilidades de olvidar una.

> El id del job es `ci-ok`; el nombre visible, que es lo que GitHub usa como contexto del check,
> sigue siendo `CI OK`. Cambiar el nombre visible exige cambiar el ruleset el mismo día; de lo
> contrario, ningún PR se integra.

Las dos trampas siguientes tienen la misma apariencia: el gate **parece** que protege, pero no protege.
Ambas ya están resueltas en `ci.yml`; están escritas aquí para que no vuelvan.

### 1. Un job que falla deja el agregado en *skipped*, no en *failed*

Con `needs:` solo, un job que falla hace que el dependiente sea **omitido**, y una comprobación
obligatoria que aparece como *skipped* **no bloquea el merge**. Resuelto con `if: always()` y una
comprobación explícita de `result` de cada job.

### 2. Un job de gate fuera de `needs` es invisible para el agregado

Medido el **2026-08-24**, con el antiguo job `enforce-pr-source` (que rechazaba los PR a `main`
procedentes de fuera de `develop`): **no estaba** en el `needs` de `CI OK`. Consecuencia real:

| PR de `feature/x` → `main` | Resultado |
| --- | --- |
| `PR para main so a partir de develop` | rojo |
| `CI OK` | **verde** |

Al exigir solo `CI OK`, el merge pasaba pese a que el gate gritaba. El job era un adorno.

El parche — marcar **ambas** comprobaciones en la pantalla de GitHub — se descartó: depende de que
alguien recuerde marcar una casilla cada vez que nace un gate nuevo, y nadie lo recuerda. La conexión
pasó al código, dentro de `ci.yml`.

**Al añadir un job nuevo a `ci.yml`:** pon su nombre en `needs` de `ci-ok` **y** en la lista del
`for`. Un job fuera de esa lista no hace fallar nada. La prueba es directa: rompe el job a propósito
en un PR en draft y confirma que `CI OK` queda en rojo.

## Revisión de PR — CODEOWNERS

Quién debe aprobar cada cosa está en [`.github/CODEOWNERS`](../.github/CODEOWNERS). Hoy hay **tres
responsables de todo**: `@moura-erm`, `@samuel-matos-erm` y `@Yuri-Stavel`. Con el ruleset pidiendo
una aprobación de CODEOWNERS, **una** aprobación de **cualquiera de los tres** permite el merge.
Desde la SPEC-RM-06 el archivo se **genera** a partir de `owners` de cada `unit.yaml` y de
`tooling/repo.yaml` (`uv run dev gen`); no lo edites a mano.

### Dos trampas que fallan en silencio

**1. Un code owner sin permiso de escritura se ignora sin aviso.** GitHub no solicita su revisión y
el PR parece no tener responsable.

> **En este repositorio no hay nada que configurar y no sirve de nada buscar.** `moura-erm` es una
> cuenta **personal** (`"type": "User"` en la API de GitHub), y un repositorio de cuenta personal
> tiene solo dos niveles — propietario y colaborador — con **todo colaborador teniendo ya push**.
> Por eso la pantalla *Settings → Collaborators and teams* no muestra un menú de nivel aquí: no
> existe ninguna elección que hacer.
>
> La comprobación vuelve a ser válida si el repositorio migra a una **organización**: allí existen
> Read/Triage/Write/Maintain/Admin y quien quede en *Read* desaparece de CODEOWNERS en silencio.

La prueba que vale en ambos casos: abre un PR y comprueba si GitHub solicita automáticamente la
revisión de los responsables. Un nombre de usuario incorrecto en el archivo falla igual y también en silencio.

**2. El autor de un PR nunca puede aprobar su propio PR.** Es una regla de plataforma de GitHub; no
existe una configuración que la eluda. Con tres responsables dejó de bloquear: quien abre el PR
queda cubierto por los otros dos. El ruleset añade una regla parecida: **quien hizo push al final**
tampoco aprueba (*require last push approval*), para que nadie apruebe el PR de un compañero y
después haga push de código propio encima.

### Eliminación, force-push y bypass

El ruleset de `main` bloquea force-push y eliminación, y nace **sin nadie en la lista de bypass**.
Esto cierra lo que la protección clásica dejaba abierto: allí, el administrador podía saltarse todas
las reglas a la vez, incluso integrar con CI en rojo.

> **Si necesitas una válvula de escape** (los otros dos responsables no están disponibles en una
> urgencia), añade el rol de administrador en *bypass actors* del ruleset, **con el modo "pull
> request only"**: el bypass queda restringido al momento del merge y aparece en el PR. Hazlo como
> decisión registrada, no como atajo.

### Cuándo cambiar de diseño

Pasa a **responsables por área** (p. ej., cada producto con quienes lo modifican, `tooling/` y
`.github/` con quienes cuidan las herramientas) cuando el equipo supere unas cinco personas abriendo
PR, **o** cuando aparezca un área con un responsable natural claro y el revisor de turno se convierta
en un mero trámite. La SPEC-RM-06 ya permite este cambio, generando CODEOWNERS a partir del
responsable de cada unidad.

El costo de dividir es la cola: el PR pasa a esperar a la persona correcta, no a cualquiera.

## Por qué un gate en el servidor y no solo por convención

La convención verbal falla en silencio. El ruleset hace que GitHub rechace el push directo, el merge
sin `CI OK` y el merge sin revisión de un responsable, sin depender de que alguien recuerde la regla.
Si la decisión evoluciona, regístrala como ADR en [kb/decisoes/](kb/decisoes/README.md), usando
[kb/templates/decisao-padrao.md](kb/templates/decisao-padrao.md).

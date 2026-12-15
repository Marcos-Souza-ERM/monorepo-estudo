# Versionado, release y despliegue

> Cómo se versiona cada unidad de forma independiente, cómo una app se convierte en release y cómo
> llega el release a Fabric, pasando por homologación y producción. Lee esto antes de cambiar una
> versión o publicar.
>
> Las unidades y las reglas entre ellas: [ARQUITETURA.md](ARQUITETURA.md). Decisiones:
> [ADR 002](kb/decisoes/002-versionamento-independente-por-pacote.md) (versión por unidad),
> [ADR 009](kb/decisoes/009-trunk-based-e-release-por-app.md) (trunk-based y release por app),
> [ADR 010](kb/decisoes/010-python-3-13-e-lock-unico.md) (Python 3.13 y un único lock).
> El paso a paso de Fabric: [deploy/fabric/README.md](../deploy/fabric/README.md).

---

## 1. El modelo en una frase

**Cada unidad tiene su propia versión y se actualiza por separado; la app solo cambia de versión en
el release, después de probar que todo el conjunto funciona; y lo que va a Fabric es siempre el
conjunto completo, verificado por hash.**

```mermaid
flowchart LR
    E[edito una librería] --> B["dev bump lib patch<br/>(solo cambia su versión)"]
    B --> R["dev release app patch<br/>(prueba las dependencias, incrementa la versión de la app, guarda el manifiesto)"]
    R --> PR["PR con el bump y el manifiesto<br/>(CI construye los wheels una vez y simula la promoción)"]
    PR --> M["main: release.yml promueve el artefacto de CI<br/>y crea la etiqueta app@versión y el GitHub Release"]
    M --> H[homologación: publicación y smoke manuales]
    H --> P[producción: el mismo artefacto, después de la aprobación]
```

## 2. Versión independiente por unidad

Modificar una unidad solo incrementa su versión. Las demás permanecen como están.

```bash
uv run dev version                          # la versión de cada unidad
uv run dev bump notifications patch         # 0.3.0 -> 0.3.1, solo ella
uv run dev bump notifications minor         # 0.3.0 -> 0.4.0
uv run dev bump notifications 1.4.0         # versión explícita
```

Esto no rompe nada por dos motivos:

1. **Dependencia interna sin versión fijada.** Una unidad depende de `"davbr-notifications"`, nunca
   de `"davbr-notifications==0.3.0"`. En el workspace, todos usan la versión que está en el árbol.
2. **La dependencia solo desciende** ([ARQUITETURA.md](ARQUITETURA.md), sección 3). Una integración
   no es importada por otra integración ni por una capability: el alcance de un cambio es la unidad,
   quienes están por encima de ella y la app.

**Un solo lock.** El monorepositorio tiene un workspace `uv` y un `uv.lock`, en Python 3.13. Por eso
las dependencias de terceros se declaran como rangos, nunca con una versión exacta fijada en un
miembro: todos los miembros deben seguir siendo resolubles conjuntamente.

```bash
uv sync --group dev --group test            # SIEMPRE con los grupos: sin ellos uv desinstala el de pruebas
```

### El gate que impide el mismo número con otro contenido

`dev check` (hook y CI) falla cuando `src/` de una unidad del conjunto de dependencias de una app
cambió desde el último release de esa app y su versión no se incrementó. El punto de comparación es
el último commit que guardó `.releases/<app>.json`. El mensaje ya incluye el comando:
`uv run dev bump <unidade> patch`.

Esto existe porque el número, por sí solo, no prueba el contenido. El 2026-09-01 un paquete conservó
el mismo número con otro contenido, Fabric mantuvo el antiguo y la ejecución terminó con `ImportError`.
En la primera ejecución del gate, el 2026-11-03, aparecieron tres casos reales del mismo tipo.

## 3. El release de la app: probar el resultado

Cambiar el número de la app no impide que falle. Lo que protege es ejecutar las pruebas de la app
contra las versiones nuevas de las unidades **antes** de servirlas. Por eso cada despliegue pasa por
`release`.

```bash
uv run dev release field-sync-job patch --dry-run    # muestra las dependencias y lo que cambiaría
uv run dev release field-sync-job patch              # lo hace de verdad
```

El `release` trabaja sobre el **conjunto de dependencias** de la app: la app y todo aquello de lo que
depende, calculado a partir de `depends_on` de los `unit.yaml`, con las dependencias primero. Nadie
enumera paquetes a mano.

```mermaid
flowchart TD
    S[dev release field-sync-job patch] --> T[1. Pruebas del conjunto y paridad]
    T -->|falló| X[DETENER: corregir antes de servir]
    T -->|pasó| L[2. Gate de versión y límites]
    L --> B[3. Incrementa la versión de la APP: único momento en que cambia]
    B --> W[4. Ensayo del build del conjunto en dist/app/]
    W --> D[5. Guarda .releases/app.json: el manifiesto, sin hash]
    D --> P[PR con el bump y el manifiesto]
```

El **manifiesto** (`.releases/<app>.json`, versionado) guarda solo las decisiones: la app, la versión,
la versión de cada unidad del conjunto y los terceros que necesita el Built-in de Fabric
(`deploy/fabric/apps.yaml`, hoy `reportlab`).

El **BOM** (`dist/<app>/<app>.bom.json`) se genera mediante el build y añade el archivo y el **sha256**
de cada wheel, en el orden de instalación. Vive en el artefacto de CI y en el GitHub Release, **no en
git**: el hash de un archivo generado no es una fuente, porque depende de la máquina que lo generó.
Dos builds consecutivos en la misma plataforma producen el mismo sha256 (medido el 2026-11-03), pero
el wheel hecho en Windows no tiene el mismo sha256 que el hecho en Linux: el ZIP registra la plataforma
de origen (medido el 2026-11-19, 12 de 12 wheels). Por eso el build oficial es uno solo, el de CI en
Linux, y el build de `dev release` en tu máquina es solo un ensayo.

## 4. Del PR a la etiqueta y al GitHub Release

El build oficial ocurre **una vez**, en el job *Build de los wheels* de CI del PR, en Linux. El
artefacto se guarda como `release-candidate-<árvore>`, donde `<árvore>` es el hash del árbol de
archivos que CI probó.

En un PR de release (el que cambia `.releases/<app>.json`), el mismo job **simula la promoción**:
encuentra el artefacto por el árbol, lo descarga, comprueba y prepara la publicación, deteniéndose
antes de crear la etiqueta y el release. Lo que fallaría en el release real falla aquí, en el PR.

Cuando el PR entra en `main`, `.github/workflows/release.yml` **no construye nada**. Ejecuta
`scripts/release_promote.py`, el mismo script de la simulación:

1. `plan`: decide qué apps tienen un manifiesto nuevo y todavía no tienen GitHub Release;
2. `locate`: encuentra el artefacto del árbol del commit y comprueba que proviene de CI de este
   repositorio. Si `main` avanzó después de CI del PR, el árbol es otro, no hay artefacto y el release
   falla pidiendo una nueva ejecución de CI, en vez de publicar un paquete que nadie probó;
3. `verify`: comprueba cada wheel frente al BOM y el BOM frente al manifiesto incluido en el commit;
4. `publish`: crea juntos la etiqueta `<app>@<versão>` y el GitHub Release, con los wheels,
   `requirements.lock`, el BOM y el instalador. Solo GitHub Actions crea estas etiquetas: el ruleset
   `tags-de-release` (`scripts/setup-rulesets.sh`) rechaza a cualquier otra persona.

La etiqueta no es el disparador, deliberadamente: una etiqueta creada por el propio workflow no
dispara otro workflow, y es él quien la crea.

## 5. Homologación y producción (hoy, manuales)

No hay un job de homologación ni de producción en GitHub. La infraestructura (entornos, service
principal y workspaces) todavía no está lista y estos jobs nunca se ejecutaron: se omitían sin la
variable `FABRIC_DEPLOY_ENABLED`. Hoy:

- **Homologación:** publica los archivos del GitHub Release en Built-in (sección 6) y ejecuta el
  smoke en Fabric. Instala mediante el BOM y falla si Built-in no tiene exactamente los wheels del release.
- **Producción:** el mismo artefacto, después del smoke de homologación y la aprobación de los responsables.
- **El notebook comprueba el sha256 de cada wheel al instalarlo** y se detiene si falta alguno o no
  coincide. Es la última protección y es independiente de GitHub.

El mismo artefacto en ambos: producción recibe exactamente los wheels que pasaron en homologación.
El entorno es promoción, no rebuild.

## 6. Publicar en Fabric: el conjunto completo, en *Resources → Built-in*

Un notebook Python de Fabric no tiene Environment. Los `.whl` van en la **raíz** de *Resources →
Built-in*, y la instalación solo vale para la sesión: se ejecuta en cada ejecución programada
([nota](kb/notebook-python-do-fabric.md)).

El `dist/<app>/` que genera `dev build <app>` es exactamente lo que va a Built-in: los wheels del
conjunto de dependencias, `<app>.bom.json`, `bom_install.py` y `requirements.lock` (solo registro).

```bash
python deploy/fabric/publish.py plan --app field-sync-job --builtin <pasta-do-builtin>   # muestra
python deploy/fabric/publish.py sync --app field-sync-job --builtin <pasta-do-builtin>   # aplica
```

`publish.py`:

- **sube** todos los wheels del conjunto, el BOM y el instalador, incluso los que no cambiaron de
  número (el mismo número puede tener otro contenido);
- **elimina** los demás wheels de nuestras unidades (las versiones antiguas);
- **conserva** el resto: `reportlab` y cualquier archivo que no sea un wheel nuestro.

**El notebook instala mediante el BOM** (el setup, el job, el panel, el vigilante y el smoke): instala
exactamente los wheels enumerados, en el orden del conjunto, y se detiene si falta alguno o tiene un
sha256 diferente. No hay una lista fija de paquetes en el notebook.

**Punto abierto: el transporte.** Fabric no documenta una API para escribir en Built-in. Hasta que
`publish.py probe` confirme una vía en homologación, la publicación se hace mediante *Publish Resource
Folder* de la extensión de Fabric para VS Code, con la carpeta preparada por `publish.py sync`. El
paso a paso está en [deploy/fabric/README.md](../deploy/fabric/README.md).

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Tú
    participant Rel as dev release
    participant CI as CI del PR
    participant GH as release.yml
    participant BI as Fabric · Resources › Built-in
    Dev->>Rel: dev release field-sync-job patch
    Rel->>Rel: pruebas del conjunto + paridad + bump de la app + manifiesto
    Dev->>CI: abre el PR con el bump y el manifiesto
    CI->>CI: construye los wheels una vez, guarda el artefacto y simula la promoción
    Dev->>GH: merge en main
    GH->>GH: encuentra el artefacto del árbol, comprueba, crea la etiqueta y el GitHub Release
    Dev->>BI: publish.py sync + Publish Resource Folder (homologación)
    Dev->>BI: smoke: instala mediante el BOM y comprueba el sha256
    Dev->>BI: el mismo artefacto en producción, después de la aprobación
```

## 7. Chuleta de comandos

| Quiero… | Comando |
|---|---|
| Crear una unidad nueva | `uv run dev new <kind> <id> --depends-on <ids>` ([ARQUITETURA.md](ARQUITETURA.md), sección 8) |
| Ver la versión de cada unidad | `uv run dev version` |
| Incrementar la versión de **una** unidad | `uv run dev bump <unidade> <patch\|minor\|major\|X.Y.Z>` |
| Ver qué afecta la rama | `uv run dev affected` |
| Ejecutar las pruebas (todas o solo las afectadas) | `uv run dev test [--affected]` |
| Gate único (manifiesto, versiones, límites, mypy) | `uv run dev check` |
| Empaquetar el conjunto de dependencias de una app, con BOM | `uv run dev build <app>` (en `dist/<app>/`) |
| Generar el wheel de una unidad independiente | `uv run dev build <unidade>` |
| Ver el release sin hacer nada | `uv run dev release <app> <parte> --dry-run` |
| Release de una app (con pruebas) | `uv run dev release <app> <parte>` |
| Ver qué haría el despliegue en Built-in | `python deploy/fabric/publish.py plan --app <app> --builtin <pasta>` |

## 8. Errores que este modelo evita

- **Republicar todo al modificar una unidad** → `bump` modifica una sola; la versión de la app solo
  aumenta en el release.
- **Servir una unidad nueva sin probar la app** → `release` ejecuta las pruebas del conjunto y la
  paridad antes de incrementar la versión de la app; si falla, detiene todo.
- **Mismo número, otro contenido** → el gate de versión en `dev check`, el BOM con sha256 y el smoke.
- **Versiones fijadas en cascada** → dependencias internas sin `==`; un solo lock, con rangos.
- **Wheel olvidado en Fabric** → el conjunto viene del manifiesto y el instalador rechaza lo que no
  coincide con el BOM.
- **Paquete publicado diferente del probado** → el build oficial es uno solo, en CI del PR; el release
  solo promueve ese artefacto, después de comprobar el árbol de archivos y el sha256 de cada wheel.
- **Credencial de Fabric al alcance de un job de GitHub** → el workflow de release no usa credenciales
  de Fabric; la publicación en producción es manual y depende de la aprobación de los responsables.

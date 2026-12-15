# Base de conocimiento de la plataforma

Conocimiento **destilado** de todo el monorepositorio: lo que la IA lee al inicio de cada sesión en
lugar de volver a explorar el código, y lo que una persona nueva lee antes de abrir la documentación
extensa.

No sustituye la documentación extensa: resume y señala. Regla completa y mapa de las fuentes extensas:
[fontes/README.md](fontes/README.md).

## Dos KB: la de la plataforma y la de cada producto

`Br-Automation` es un monorepositorio: unidades de plataforma en `libs/`, productos en `products/`
y apps en `apps/`. La KB sigue esta división desde la SPEC-RM-60:

| KB | Qué guarda |
|---|---|
| `docs/kb/` (esta) | lo que vale para todo el monorepositorio: Fabric, Delta, despliegue, herramientas, flujo de trabajo y decisiones de arquitectura |
| [`products/field-automation/docs/kb/`](../../products/field-automation/docs/kb/README.md) | lo que solo tiene sentido en el producto de campo: capas de un survey, checkpoint, correo de campo, plantillas en blanco y decisiones del producto |

En caso de duda, la nota queda aquí. Notas como [delta-log-nao-se-limpa.md](delta-log-nao-se-limpa.md)
usan ejemplos de campo, pero el mecanismo que describen vale para cualquier proyecto que use delta-rs.
La pregunta decisiva es: **¿un segundo producto necesitaría esta nota?** Si es así, es de la plataforma.

Cada nota lo declara en el frontmatter:

```yaml
escopo: plataforma     # vale para todo el monorepositorio
escopo: field-sync     # solo tiene sentido dentro del producto de campo
```

## Las notas

Completa esta tabla a medida que crezca la KB. **Una nota nueva sin una línea aquí queda invisible.**

| Nota | Alcance | Para qué | Qué gasto evita |
|---|---|---|---|
| [mapa-codigo.md](mapa-codigo.md) | plataforma | dónde está cada cosa, quién puede importar a quién | recorrer todo el repositorio para encontrar un módulo |
| [glossario.md](glossario.md) | plataforma | términos de negocio y siglas del dominio | deducir términos a partir del código |
| [gotchas.md](gotchas.md) | plataforma | defectos ya pagados: síntoma → causa → solución; incluye **tres puntos abiertos**: la clave `signature` (en vez de `signature_field`) impide que la firma de la ficha de temperatura de perforación aparezca en el PDF, y las dos correcciones posibles cambian el impreso; la medición en Fabric de la caché del historial de archivos, que aumenta después de la ventana de polvo; y la sesión de más de una hora, en que vencen sin renovación los tokens de ArcGIS y OneLake (issue 159 del repositorio anterior, no migrada) | volver a depurar el mismo bug, borrar una clave de diseño que el aviso del log dice ignorar pero el renderizador lee, leer en el panel el historial anterior a la última escritura del job, dejar que una sesión del panel pase de una hora o interpretar `Afetadas:` de un PR con bump como el alcance del cambio |
| [ambiente-local-no-windows.md](ambiente-local-no-windows.md) | plataforma | las 4 dificultades de preparar y usar el entorno en Windows corporativo: política `AllSigned`, `uv` fuera del PATH, `uv sync` sin grupos que los elimina y el `python` del PATH que no ve los paquetes del repositorio | perder una tarde en la configuración, trabajar con la mitad de las dependencias sin darse cuenta o concluir que un comando de la app está roto cuando el intérprete es incorrecto |
| [o-tool-mente-que-deu-certo.md](o-tool-mente-que-deu-certo.md) | plataforma | el patrón de defecto más costoso de las herramientas y la pregunta que obliga a hacer | encontrar el quinto agujero del scaffolder de la forma difícil |
| [notebook-python-do-fabric.md](notebook-python-do-fabric.md) | plataforma | las 6 trampas del notebook Python: orden de las celdas, lakehouse entre workspaces, wheels en `builtin/`, `%run` que exige una celda exclusiva — ni siquiera con un comentario, a diferencia de `%pip` —, `widgets.Output` que no muestra nada, ni siquiera el error, y el nombre de quien ejecuta, que sale de `runtime.context["userName"]` y nunca de una variable de entorno | perder una ejecución de smoke por configuración borrada en silencio, no entender por qué falla `%run` mientras `%pip` convive con código, crear una pantalla con un botón que funciona pero no muestra nada, o registrar un autor que cualquiera puede falsificar |
| [secret-do-key-vault-usa-hifen.md](secret-do-key-vault-usa-hifen.md) | plataforma | por qué el secreto de Key Vault usa guion y la variable de entorno conserva el guion bajo, el único punto donde traducir `_` por `-`, los tres almacenes de secretos (uno por sistema) y por qué busca la app y no el notebook | renombrar `ARCGIS_USERNAME` en decenas de archivos, romper la variable de entorno con un guion, buscar el secreto en el almacén equivocado o convertir un secreto ausente en una falsa alarma cada 5 minutos |
| [delta-log-nao-se-limpa.md](delta-log-nao-se-limpa.md) | plataforma | por qué crece `_delta_log`, qué disminuye realmente (medido el 2026-09-06: −76 % de archivos, −51 % en tiempo de escritura) y el modelo de costo de escritura | culpar al mantenimiento de las 04:00, que estructuralmente no trata esto; o concluir que limpiar no vale la pena a partir de una prueba en una tabla pequeña |
| [de-onde-sai-a-branch.md](de-onde-sai-a-branch.md) | plataforma | trunk-based: la rama de trabajo sale de `main` y vuelve a `main` mediante un PR pequeño con squash; `develop` y `testing` se archivaron; el draft PR es la pista libre | abrir un PR hacia `develop` por costumbre o enviar un PR grande pensando que todavía existe un amortiguador antes de `main` |
| [codigo-que-ninguem-liga.md](codigo-que-ninguem-liga.md) | plataforma | cinco fragmentos que ningún composition root instancia y la búsqueda de una línea que lo revela: **pregunta abierta**, con issue propia: ¿trabajo futuro o código muerto? | invertir una tarde arreglando, probando o eliminando código que nadie ejecuta sin saber cuál de los dos casos es |
| [hook-e-ci-precisam-checar-a-mesma-coisa.md](hook-e-ci-precisam-checar-a-mesma-coisa.md) | plataforma | por qué hook y CI deben ejecutar la misma versión, alcance, plugins y configuración; y los 4 casos medidos en 2026-09 (mypy 1.8 frente a 2.x, lote frente a objetivo fijo, D401 que no lee portugués y `args:` en el hook silenciando `.flake8`) | perder tiempo pensando que el propio cambio rompió algo cuando el hook bloquea por una línea ajena que CI nunca vio |
| [products/field-automation/docs/kb/](../../products/field-automation/docs/kb/README.md) | field-sync | la KB del producto de campo: capas de un survey, `last_poll_utc` que no es latido, el conector de correo, plantillas en blanco y decisiones 006 y 007 | buscar aquí lo que es solo de campo |
| [fontes/README.md](fontes/README.md) | plataforma | la regla de la fuente destilada y el mapa de documentos extensos | releer un documento extenso que ya tiene nota o no encontrar el que aún no la tiene |
| _ejemplo:_ [runbooks/\<nome\>.md](runbooks/README.md) | — | _paso a paso operativo_ | _releer todo el documento extenso_ |
| [decisoes/001-rbac-de-renderizacao-recomendado.md](decisoes/001-rbac-de-renderizacao-recomendado.md) | plataforma | por qué se recomienda RBAC de renderizado, pero no se genera en el scaffold | reintroducir roles de otro proyecto como si fueran genéricos |
| [decisoes/002-versionamento-independente-por-pacote.md](decisoes/002-versionamento-independente-por-pacote.md) | plataforma | por qué cada paquete se versiona por separado y la app solo incrementa su versión en el release | reintroducir lockstep y republicar los 9 por causa de 1 |
| [decisoes/003-microservico-e-opcao-nao-meta.md](decisoes/003-microservico-e-opcao-nao-meta.md) | plataforma | por qué un microservicio es una opción de extracción, no una meta; criterio para decidir cuándo extraer | fragmentar por principio y caer en el monolito distribuido |
| [decisoes/004-failover-de-email-so-em-falha-confirmada.md](decisoes/004-failover-de-email-so-em-falha-confirmada.md) | plataforma | la ruta de respaldo de correo solo entra ante un rechazo con respuesta, nunca ante timeout; un adjunto por encima del límite se envía con aviso en el cuerpo; y el contrato de **Email Gateway V2** desde 2026-09-16 (`To` en lista, límite medido de 25 MiB, `messageId` en caso de éxito, `/Health` para comprobar la ruta sin gastar un correo) | «mejorar» el failover para activarlo también ante timeout y duplicar el correo; enviar destinatarios concatenados en un campo `To` y recibir `502` sin causa; confiar en un límite de adjuntos informado en vez de medido |
| [decisoes/005-branch-sai-da-main.md](decisoes/005-branch-sai-da-main.md) | plataforma | **sustituida por la 009.** Por qué la rama de trabajo pasó a salir de `main`, qué costaba esa elección cuando `develop` estaba por delante y por qué no fue necesario cambiar el gate de CI | reabrir la discusión sin saber lo que ya se evaluó o modificar `enforce-pr-source` pensando que bloquea el origen |
| [decisoes/008-estrutura-apps-products-libs.md](decisoes/008-estrutura-apps-products-libs.md) | plataforma | estructura `apps/`, `products/`, `libs/` y criterio de promoción a `libs/` por potencial de reutilización (las cuatro preguntas) | crear un `core` o `persistence` global, una carpeta `adapters/` de nivel superior o esperar al segundo producto para extraer lo que ya es genérico |
| [decisoes/009-trunk-based-e-release-por-app.md](decisoes/009-trunk-based-e-release-por-app.md) | plataforma | trunk-based con etiqueta por app y entornos como promoción del mismo artefacto; sustituye a la 005 en la SPEC-RM-05 | volver a tener una `develop` compartida y bloquear el release de un producto por otro |
| [decisoes/010-python-3-13-e-lock-unico.md](decisoes/010-python-3-13-e-lock-unico.md) | plataforma | Python 3.13 oficial y mínimo (TI prohíbe versiones inferiores); un `uv.lock` para el monorepositorio | fijar una versión exacta en un miembro y romper la resolución del workspace; actualizar Python junto con un cambio de carpeta |
| [decisoes/011-tooling-proprio-antes-de-moon.md](decisoes/011-tooling-proprio-antes-de-moon.md) | plataforma | CLI `dev` propia para afectados, build y release; condición para evaluar moon | adoptar un orquestador nuevo sin que se cumpla la condición y mantener dos grafos |
| [decisoes/012-manifesto-unit-yaml.md](decisoes/012-manifesto-unit-yaml.md) | plataforma | `unit.yaml` por unidad, schema v1 y lo que se genera a partir de él | editar `.importlinter` o `CODEOWNERS` a mano; inflar el schema con campos sin uso |
| [decisoes/013-granularidade-de-pacotes.md](decisoes/013-granularidade-de-pacotes.md) | plataforma | un paquete por librería, `davbr_platform` consolidado, un paquete por producto | dividir el producto en paquetes sin release independiente y llenar Built-in de wheels |
| [decisoes/014-confidencialidade-de-cliente-no-repositorio.md](decisoes/014-confidencialidade-de-cliente-no-repositorio.md) | plataforma | ningún dato de cliente versionado, configuración de cliente fuera del código, repositorio propio solo por contrato | versionar un workflow de producción o una fixture real de cliente |
| [decisoes/015-nomes-finais-na-onda.md](decisoes/015-nomes-finais-na-onda.md) | plataforma | la unidad nace con el nombre `davbr_` definitivo y los consumidores cambian el import en el mismo PR | mover sin renombrar y refactorizar cada consumidor dos veces |
| [decisoes/016-dois-motores-delta-ate-decisao.md](decisoes/016-dois-motores-delta-ate-decisao.md) | plataforma | Spark y delta-rs como adapters hermanos hasta la decisión con mediciones | eliminar un motor en medio de la refactorización estructural |
| [decisoes/017-poda-antes-de-mover.md](decisoes/017-poda-antes-de-mover.md) | field-sync | el código que no se ejecuta en producción se elimina antes de moverlo, con la etiqueta `pre-poda-refatoracao` | migrar un flujo inactivo y arrastrar un defecto inadvertido |
| [decisoes/018-excecao-porta-publicada-pelo-canal.md](decisoes/018-excecao-porta-publicada-pelo-canal.md) | plataforma | `davbr_notifications` publica `EmailSenderPort`; única excepción a la regla del puerto del consumidor | extender la excepción a otras librerías o repetir el contrato de correo en cada producto |

## Cómo mantenerla

- **Escribir una nota nueva:** copia [templates/nota-padrao.md](templates/nota-padrao.md) (nota común)
  o [templates/decisao-padrao.md](templates/decisao-padrao.md) (ADR) y completa el frontmatter.
- **`cobre:`** hace funcionar la detección automática: enumera la ruta más **específica** que todavía
  representa la nota. Una ruta amplia se dispara en cada commit y genera ruido; una alerta ruidosa
  se ignora. `cobre: []` para la nota que deliberadamente no deriva de código (glosario, gotchas, fuentes).
- **Detección automática:** `.claude/scripts/kb-freshness.sh` se ejecuta al inicio de cada sesión (hook
  `SessionStart`, solo lectura, registrado en `.claude/settings.json`) y avisa cuando una ruta cubierta
  recibió un commit después de la nota.
- **Auditoría:** `/kb-sync` (definido en `.claude/commands/kb-sync.md`) comprueba toda la KB frente
  al código, decide por el protocolo A → B → C
  ([decision-protocol.md](../../.github/agents/skills/decision-protocol.md), con el papel de las
  empresas a cargo del agente [software-engineer.agent.md](../../.github/agents/software-engineer.agent.md))
  y aplica. Buen hábito: antes de abrir un PR. **No pide aprobación**: informa al final y el diff
  del PR es donde se revisa.
- **Una falsa alarma deja rastro:** el detector borra la señal cuando la **nota** recibe un commit.
  ¿Auditaste y concluiste que no hay nada que corregir? Regístralo en una sección `## Revisões` al
  final de la nota, con la fecha y el motivo. Sin esto, la misma alerta vuelve en cada sesión, y las
  alertas que no piden ninguna acción hacen que la persona las ignore todas. Una falsa alarma
  **no** se resuelve cambiando `cobre:`.

## Regla innegociable

Ninguna nota puede contener el valor de una variable de entorno, credencial, token, cadena de conexión,
ID de recurso o entorno, ruta absoluta de máquina o correo de una persona. Van a git y se convierten
en contexto para IA. Cita el **nombre** de la variable; `.env.sample` es la referencia, nunca `.env`.

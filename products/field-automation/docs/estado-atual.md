# Estado actual del producto de campo

> Solo mira hacia adelante: lo que funciona hoy, lo que falta para cerrar la refactorización y lo que
> espera una decisión. El historial (la absorción de `automacao-campo`, las fases, el handoff de 2026-08)
> está en [docs/legado/absorcao/](../../../docs/legado/absorcao/). El estado de cada spec de la
> refactorización está en la tabla de [specs/README.md](../../../docs/planning/refatoracao-monorepo/specs/README.md).
>
> Actualizado el 2026-11-05, al finalizar la SPEC-RM-60 en el código.

## 1. Lo que existe hoy

| Componente | Dónde | Versión |
|---|---|---|
| El producto | `products/field-automation` (`davbr_field_automation`) | 0.6.0, `pilot` |
| El job de campo, programado en Fabric | `apps/field-automation/field-sync-job` (`field_sync_job`) | 0.2.32, `production` |
| El panel de mantenimiento y el vigilante (notebooks Python) | `apps/field-automation/field-sync-job/notebooks/maintenance/` | vienen en el wheel de la app |
| Las librerías que usa el producto | `libs/` (platform, arcgis, fabric, notifications, document-rendering, tabular-export, templating, workflow-execution, incremental-processing, artifact-lifecycle) | cada una tiene la suya; `uv run dev version` |

El job funciona con dos motores Delta, Spark y delta-rs, como adapters hermanos de cada dominio
([ADR 016](../../../docs/kb/decisoes/016-dois-motores-delta-ate-decisao.md)); elegir uno solo es
una decisión que requiere mediciones, después de la refactorización.

La refactorización del código terminó: las specs RM-00 a RM-60 están implementadas en el código,
los paquetes antiguos (`packages/`) se retiraron y los notebooks solo importan y llaman a la app.

## 2. Lo que falta para cerrar la refactorización (nada de esto es código)

El paso a paso para probar y cambiar el job en producción está en
[validacao-e-substituicao.md](validacao-e-substituicao.md). En el orden en que tiene sentido:

1. **Los PR.** El trabajo de las specs está en commits locales; el push y los PR son tuyos.
2. **El cambio a trunk-based (RM-05)**, el día acordado con el equipo: último PR `develop → main`,
   `scripts/setup-rulesets.sh --apply`, archivar `develop` y `testing`, retirar `develop` del disparador
   de CI, `scripts/setup_github_trabalho.py --apply` y crear el proyecto desde la interfaz.
3. **Los entornos de Fabric (RM-07):** `release.yml` no tiene un job de homologación ni de producción y
   la publicación en Built-in y la prueba smoke son manuales. Su automatización (entornos en GitHub y
   service principal) queda para cuando la infraestructura esté lista. El diseño está en
   [deploy/fabric/README.md](../../../deploy/fabric/README.md).
4. **El release de prueba** (`uv run dev release field-sync-job patch`), el primero con el BOM solo
   de unidades nuevas. Después, hay que importar de nuevo el panel y el vigilante en el workspace y
   eliminar de allí el antiguo `manutencao_definicoes`.
5. **Las pruebas smoke en Fabric**, que cierran las specs que dependen de ellas:
   - Python 3.13 en el notebook (RM-04), y si Metadata 2.4 (`hatchling==1.31.0`) todavía es necesario;
   - `davbr_fabric` en homologación (RM-12);
   - los adapters Spark de ejecución, checkpoint y rastreo (RM-30 a RM-32);
   - el producto y el job, con los dos motores (RM-40, RM-50);
   - el panel de mantenimiento de extremo a extremo, con un survey de prueba (RM-52): declarar sin
     desactivar, desactivar, vista previa del avance, avanzar, reprocesar, comprobar, volver a activar
     y probar el vigilante con una ventana vencida. En la misma prueba, confirmar si ArcGIS acepta
     el GUID sin llaves al subir del repeat hasta la respuesta.
6. **Limpieza en Fabric, después del primer release de producción sin los paquetes antiguos (RM-60):**
   eliminar del Built-in de homologación y de producción los wheels antiguos (`davbrcore`, `davbrgis`
   y los demás), conservando los de terceros; y marcar como `lifecycle: production` las unidades que
   pasaron por el release de producción.

## 3. A la espera de la decisión del responsable

- **La eliminación de código sin uso (RM-03, M01 a M11).** Funcionalidades que existen en el código
  pero no funcionan en producción. Para cada una: eliminarla, mantenerla como piloto (con prueba de
  extremo a extremo) o mantenerla. La lista, con la descripción de cada elemento, está en
  [achados-do-codigo.md, sección 3](../../../docs/planning/refatoracao-monorepo/achados-do-codigo.md);
  los más importantes son la recepción por webhook (M01), el ETL en capas Bronze/Silver/Gold (M03) y
  la sincronización de lookup (M04). M12 ya no existe.
- **Notebooks fuera del repositorio que importan los paquetes antiguos (RM-01, C1).** Los paquetes
  `davbr*` sin guion bajo se retiraron del repositorio y del conjunto de dependencias de la app.
  Un notebook del workspace que todavía los importe fallará cuando los wheels antiguos salgan de
  Built-in (punto 6 anterior). Comprobar antes de eliminarlos.
- **Confidencialidad de clientes (ADR 014, D7):** la respuesta de PM/Legal.
- **Dos puntos abiertos en la KB de la plataforma** ([gotchas.md](../../../docs/kb/gotchas.md)): la clave
  `signature` en lugar de `signature_field`, que impide que la firma de la ficha de temperatura de
  perforación aparezca en el PDF (las dos correcciones cambian el impreso); y la medición en Fabric
  de la caché del historial de archivos.

## 4. Después de la refactorización (RM-70, backlog)

Evolución, no refactorización. Detalles en
[SPEC-RM-70](../../../docs/planning/refatoracao-monorepo/specs/SPEC-RM-70-pos-refatoracao.md):

- **Un solo motor Delta (D9)**, decidido mediante mediciones;
- **defectos antiguos de campo:** la renovación del token de ArcGIS (A06), el lookback aplicado una vez
  (A07), adjuntos y metadatos mediante `retry_session` (A08), el `workflow_id` en `list_checkpoints` de
  Azure SQL (A16), la partición en el `MERGE` de `workflow_execution_logs` (A17), la zona horaria
  explícita en `davbr_templating` (A19), entre otros;
- **Python 3.14** como estándar y liberar la versión fijada de `hatchling`, cuando Fabric lo acepte;
- **el segundo producto** incorporado al monorepositorio, con su propio plan.

## 5. Restricciones del entorno que siguen vigentes

- `uv sync --group dev --group test`, siempre con los grupos: `uv sync` sin ellos desinstala el grupo
  de pruebas ([nota](../../../docs/kb/ambiente-local-no-windows.md)).
- Un `VIRTUAL_ENV` de otro proyecto activo en la sesión se convierte en el entorno de `uv run`;
  ejecuta `unset VIRTUAL_ENV` (o abre otra terminal) antes.
- Las pruebas que se comunican con un servicio real están detrás de los marcadores `real_api` y
  `azure_sql`; la suite cotidiana es `uv run pytest -m "not real_api and not azure_sql"`.

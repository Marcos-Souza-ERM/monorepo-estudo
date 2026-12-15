# Base de conocimiento del producto de campo

Conocimiento destilado que solo tiene sentido en `davbr_field_automation` y en la app `field-sync-job`.
Lo que es válido para todo el monorepositorio (Fabric, Delta, despliegue, herramientas, decisiones de arquitectura)
está en la KB de la plataforma, en [`docs/kb/`](../../../../docs/kb/README.md), que también contiene las reglas
de escritura, `cobre:` y la auditoría (`/kb-sync`). Las dos KB siguen las mismas reglas.

Separada en la SPEC-RM-60. Si tienes dudas sobre si una nota pertenece aquí o a la plataforma:
**¿la necesitaría un segundo producto?** Si es así, pertenece a la plataforma.

## Las notas

Una nota nueva sin una línea aquí queda invisible.

| Nota | Alcance | Para qué | Qué gasto evita |
|---|---|---|---|
| [conector-mail-5-emails-por-5-minutos.md](conector-mail-5-emails-por-5-minutos.md) | field-sync | el flujo de correo usa el conector Mail, que acepta 5 llamadas cada 5 minutos **por conexión** (y 100 cada 24 h); por qué multiplicar flujos no aumenta el límite, el límite de adjuntos de 10 MB y las dos formas de perder correos en silencio | proponer más flujos de Power Automate creyendo que resuelven el rendimiento, gastar la ventana con una llamada por destinatario o investigar un «correo que no llegó» sin revisar el `429` |
| [last-poll-nao-e-batimento.md](last-poll-nao-e-batimento.md) | field-sync | `last_poll_utc` del checkpoint responde «cuánto tiempo lleva este survey sin cambios», **no** «está funcionando el job»: se desactivó la escritura exclusiva de la marca de tiempo por su costo (el 96 % de las ejecuciones no tienen cambios, de 15 a 30 s cada una); `run_cycle` en `flow_step_logs` refleja el estado del programador | concluir que el job se detuvo mirando el campo equivocado, como ocurrió en 2026-09: el error bloqueó una capa entera del plan de edición masiva |
| [layers-de-um-survey.md](layers-de-um-survey.md) | field-sync | las 3 cosas que engañan al leer las capas de un survey: modificar el repeat no actualiza el `EditDate` del main, contar filas no es contar documentos (`base_layer` de repeat + `split_by_record`) y la identidad de la capa es el `table_id`, no el alias, que cambia entre workflows del mismo survey | sumar filas y pensar que son fichas, crear una lista de reprocesamiento que pierde correcciones en repeat o consolidar capas por nombre e inventariar una capa inexistente |
| [templates-em-branco-nao-alteram-producao.md](templates-em-branco-nao-alteram-producao.md) | field-sync | por qué la generación de PDF en blanco lee `production/` pero nunca escribe allí, los dos flujos de personalización (compañero reducido frente a duplicado personalizado), por qué desaparecen las fotos adjuntas y la página de códigos en el documento en blanco y por qué el constructor del exportador prevalece sobre el JSON del diseño | reintroducir la configuración de impresión en el workflow que refleja el Lakehouse, duplicar todos los workflows por defecto y reabrir el riesgo de divergencia o permitir que una clave nueva de `global.styles` prevalezca sobre la elección de la app y llene el impreso de marcadores |
| [decisoes/006-copia-de-email-por-horario.md](decisoes/006-copia-de-email-por-horario.md) | field-sync | por qué la copia de correo por horario vive en un solo archivo en la carpeta de workflows, por qué va en `To` (el swagger de la v2 no tiene `Cc` ni `Bcc`, verificado el 2026-09-20) y por qué un archivo inválido nunca interrumpe el envío | repetir la regla en los 12 JSON de workflow; leer la ventana en UTC y equivocarse por 3 horas; resolver la lista dentro del adapter y enviar el mismo correo a públicos diferentes en el segundo intento |
| [decisoes/007-codigo-de-barras-do-id-da-amostra.md](decisoes/007-codigo-de-barras-do-id-da-amostra.md) | field-sync | por qué los QR están en una página nueva del COC, con Nº Documento y WO en la parte superior de **cada** hoja y los QR de ID y fecha/hora en la misma línea; en agua, fecha y hora son campos separados y deben formar el mismo texto en la COC y en el QR | perder el Nº Documento o la WO cuando la lista se desborda; asociar el QR de fecha/hora a la muestra equivocada; imprimir una hora y codificar otra; modificar las páginas ya aprobadas sin necesidad |

## Legado

La documentación de campo anterior a la absorción (arquitectura antigua, guías, errores conocidos y la KB
antigua) está en [`../legado/`](../legado/README.md). Es histórica: describe el paquete `automacao.campo`,
que ya no existe.

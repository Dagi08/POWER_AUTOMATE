# Acciones una por una – "RO - Recordatorios de sustentos de Planes de Acción"

19 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca todos los días a las 08:00. | 🟢 | Hora. |
| `cond_es_dia_habil` | Continúa solo de lunes a viernes. | 🟡 | Si se quita, enviaría en fin de semana. No considera feriados. |
| `cmp_fecha_hoy` | Fecha de hoy en formato `yyyy-MM-dd`. | 🔴 | El formato debe coincidir con el del JSON. |

## 2. Buscar los JSON

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `get_archivos_control_recordatorios` | Lista los archivos de la carpeta `Control Recordatorios`. | 🔴 | — |
| `fil_json_control_activos` | Deja los `.json` fuera de `Historico`. | 🟡 | **Falta excluir los de KRIs.** |
| `loop_json_control_recordatorios` | Repite por cada JSON. | 🔴 | — |
| `get_contenido_json_recordatorio` | Lee el archivo. | 🔴 | — |
| `cmp_json_recordatorio` | Lo convierte en datos utilizables. | 🔴 | — |

## 3. Primer recordatorio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_enviar_recordatorio_3` | Continúa si hoy es la fecha 3, no se envió antes y está ACTIVO. | 🟡 | Los días se cambian en Seguimiento, no aquí. |
| `loop_destinatarios_recordatorio_3` | Repite por cada responsable. | 🔴 | — |
| `send_email_recordatorio_3` | Envía "Recordatorio 1" (hoy a cuenta de prueba). | 🟢 | Destinatario, CC, asunto, texto. |
| `cmp_json_actualizado_recordatorio_3` | Marca `recordatorio_3_enviado = true`. | 🔴 | — |
| `update_json_recordatorio_3` | Guarda el JSON. Evita enviar dos veces. | 🔴 | — |

## 4. Último recordatorio y cierre

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_enviar_recordatorio_5` | Continúa si hoy es la fecha 5, no se envió antes y está ACTIVO. | 🟡 | — |
| `loop_destinatarios_recordatorio_5` | Repite por cada responsable. | 🔴 | — |
| `send_email_recordatorio_5` | Envía "Último recordatorio" (hoy a cuenta de prueba). | 🟢 | Destinatario, CC, asunto, texto. |
| `cmp_json_actualizado_recordatorio_5` | Marca `recordatorio_5_enviado = true` y `estado = CERRADO`. | 🔴 | — |
| `update_json_recordatorio_5` | Guarda el JSON. | 🔴 | — |
| `Move_file` | Mueve el JSON a `Historico`. | 🔴 | Si no se mueve, el resumen de cierre no lo encuentra. |

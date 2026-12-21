# Acciones una por una – "RO - Recordatorios de sustentos de KRIs"

20 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca todos los días a las 08:00. | 🟢 | Hora. |
| `cmp_fecha_hoy` | Fecha de hoy en `yyyy-MM-dd`. | 🔴 | — |
| `cond_es_dia_habil` | Continúa solo de lunes a viernes. | 🟡 | No considera feriados. |

## 2. Buscar los JSON

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `get_json_control_kri_activos` | Lista los archivos de `Control Recordatorios`. | 🔴 | — |
| `fil_json_kri_activos` | Deja solo los `control_recordatorios_kri_*.json`. | 🔴 | — |
| `loop_json_kri_activos` | Repite por cada JSON. | 🔴 | — |
| `get_contenido_json_kri` | Lee el archivo. | 🔴 | — |
| `cmp_json_kri` | Lo convierte en datos. | 🔴 | — |
| `cond_json_kri_activo` | Continúa si el estado es ACTIVO. | 🟡 | — |

## 3. Primer recordatorio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_enviar_recordatorio_3_kri` | Continúa si hoy es la fecha 3 y no se envió antes. | 🟡 | Los días se cambian en Seguimiento de KRIs. |
| `loop_destinatarios_recordatorio_3_kri` | Repite por cada responsable. | 🔴 | — |
| `send_email_recordatorio_3_kri` | Envía "Recordatorio 1" (hoy a cuenta de prueba). | 🟢 | Destinatario, CC, asunto, texto. |
| `cmp_json_kri_actualizado_recordatorio_3` | Marca `recordatorio_3_enviado = true`. | 🔴 | — |
| `update_json_kri_recordatorio_3` | Guarda el JSON. Evita reenviar. | 🔴 | — |

## 4. Último recordatorio y cierre

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_enviar_recordatorio_5_kri` | Continúa si hoy es la fecha 5 y no se envió antes. | 🟡 | — |
| `loop_destinatarios_recordatorio_5_kri` | Repite por cada responsable. | 🔴 | — |
| `send_email_recordatorio_5_kri` | Envía "Último recordatorio" (hoy a cuenta de prueba). | 🟢 | Destinatario, CC, asunto, texto. |
| `cmp_json_kri_actualizado_recordatorio_5` | Marca enviado y `estado = CERRADO`. | 🔴 | — |
| `update_json_kri_recordatorio_5` | Guarda el JSON. | 🔴 | — |
| `mover_json_kri_a_historico` | Mueve el JSON a `Historico`. | 🔴 | El resumen de cierre lo busca ahí. |

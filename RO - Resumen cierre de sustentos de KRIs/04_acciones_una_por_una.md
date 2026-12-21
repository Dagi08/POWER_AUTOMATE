# Acciones una por una – "RO - Resumen cierre de sustentos de KRIs"

42 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio y búsqueda del JSON

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca todos los días a las 08:00. | 🟢 | **Pasar a 17:00:** hoy coincide con Recordatorios. |
| `cmp_fecha_hoy` | Fecha de hoy en `yyyy-MM-dd`. | 🔴 | — |
| `var_total_esperados_kri` | Contador de sustentos esperados. | 🔴 | — |
| `var_total_con_sustento_kri` | Contador con sustento. | 🔴 | — |
| `var_total_sin_sustento_kri` | Contador sin sustento. | 🔴 | — |
| `var_total_archivos_kri` | Contador de archivos. | 🔴 | — |
| `var_html_detalle_resumen_kri` | Texto donde se arma la tabla. | 🔴 | — |
| `var_html_archivos_cargados_kri` | No se usa. | 🟡 | Está como número; por su nombre debería ser texto. |
| `cmp_fecha_base_resumen_kri` | Hoy menos un mes. | 🟡 | — |
| `cmp_anio_resumen_kri` | Año de esa fecha. | 🔴 | — |
| `cmp_mes_numero_resumen_kri` | Número de mes. | 🔴 | — |
| `cmp_mes_texto_resumen_kri` | Nombre del mes. | 🔴 | — |
| `cmp_nombre_json_control_kri` | Arma el nombre del JSON que buscará. | 🟡 | Debe ser igual al que crea Seguimiento de KRIs. |
| `get_archivos_control_recordatorios_kri` | Lista los archivos de `Historico`. | 🔴 | — |
| `fil_json_control_periodo_kri` | Busca el del mes. | 🔴 | — |
| `Condition` | Si lo encontró sigue; si no, termina sin avisar. | 🟡 | — |
| `get_contenido_json_control_kri` | Lee el JSON. | 🔴 | — |
| `cmp_json_control_kri` | Lo convierte en datos. | 🔴 | — |
| `cond_enviar_resumen_cierre_kri` | Continúa si hoy es la fecha de corte y no se envió antes. | 🟡 | — |

## 2. Revisión por área

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `loop_destinatarios_json_kri` | Repite por cada registro del JSON. | 🔴 | — |
| `cmp_es_area_seguros_resumen_kri` | Verdadero si es Seguros. | 🔴 | — |
| `cond_area_seguros_resumen_kri` | Si es Seguros sigue; las demás áreas no hacen nada. | 🟡 | **Falta construir la rama de las demás áreas.** |

## 3. Carpeta Seguros

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_ruta_carpeta_seguros_resumen_kri` | Ruta de la carpeta, sin `/Documentos Compartidos`. | 🔴 | — |
| `get_archivos_sustentos_seguros_kri` | Lista sus archivos. | 🔴 | — |
| `fil_archivos_validos_seguros_kri` | Quita temporales y carpetas. | 🟢 | Qué archivos cuentan. |
| `inc_total_esperados_seguros_kri` | Suma 1 a esperados. | 🔴 | — |
| `cond_tiene_sustento_seguros_kri` | ¿Hay al menos un archivo? | 🟡 | Regla de cumplimiento. |
| `inc_total_con_sustento_seguros_kri` | Sí: suma 1 a con sustento. | 🔴 | — |
| `inc_total_archivos_seguros_kri` | Sí: suma la cantidad de archivos. | 🔴 | — |
| `append_html_detalle_seguros_con_sustento_kri` | Sí: escribe la fila "Con sustento". | 🟢 | Texto. |
| `inc_total_sin_sustento_seguros_kri` | No: suma 1 a sin sustento. | 🔴 | — |
| `append_html_detalle_seguros_sin_sustento_kri` | No: escribe la fila "Sin sustento". | 🟢 | Texto. |

## 4. Carpeta GPS (última parte: después no hay correo)

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_ruta_carpeta_gps_resumen_kri` | Ruta de la carpeta. | 🔴 | — |
| `get_archivos_sustentos_gps_kri` | Lista sus archivos. | 🔴 | — |
| `fil_archivos_validos_gps_kri` | Quita temporales y carpetas. | 🟢 | Qué archivos cuentan. |
| `inc_total_esperados_gps_kri` | Suma 1 a esperados. | 🔴 | — |
| `cond_tiene_sustento_gps_kri` | ¿Hay al menos un archivo? | 🟡 | Regla de cumplimiento. |
| `inc_total_con_sustento_gps_kri` | Sí: suma 1 a con sustento. | 🔴 | — |
| `inc_total_archivos_gps_kri` | Sí: suma la cantidad de archivos. | 🔴 | — |
| `append_html_detalle_gps_con_sustento_kri` | Sí: escribe la fila "Con sustento". | 🟢 | Texto. |
| `inc_total_sin_sustento_gps_kri` | No: suma 1 a sin sustento. | 🔴 | — |
| `append_html_detalle_gps_sin_sustento_kri` | No: escribe la fila "Sin sustento". | 🟢 | Texto. |

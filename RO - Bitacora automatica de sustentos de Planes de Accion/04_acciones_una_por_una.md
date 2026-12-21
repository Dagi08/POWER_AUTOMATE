# Acciones una por una – "RO - Bitácora automática de sustentos de Planes de Acción"

21 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `When_a_file_is_created_(properties_only)` | Revisa cada 5 minutos si hay archivos nuevos en toda la biblioteca. Corre una vez por archivo. | 🟢 | Intervalo. Conviene limitarlo a la carpeta de planes. |
| `cond_es_sustento_pa` | Continúa si la ruta contiene `sustentos pa` y `pa-`. | 🟡 | Aquí se excluirían los archivos temporales. |

## 2. Datos del archivo

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_ruta_archivo` | Ruta del archivo. | 🔴 | — |
| `cmp_nombre_archivo` | Nombre del archivo. | 🔴 | — |
| `cmp_usuario_carga` | Quién lo subió. | 🔴 | — |
| `cmp_correo_usuario_carga` | Correo de quien lo subió. | 🔴 | — |
| `cmp_fecha_hora_carga` | Fecha y hora en que corre el flujo (hora Lima), no la hora exacta de subida. | 🟢 | Formato. |
| `cmp_partes_ruta` | Divide la ruta en partes. No se usa. | 🟡 | Se puede eliminar. |
| `cmp_codigo_pa` | Código del plan: nombre de la carpeta después de `Sustentos PA/`. | 🔴 | — |
| `cmp_codigo_pa_normalizado` | Limpia el código: mayúsculas, sin espacios, guion uniforme. | 🔴 | — |
| `cmp_unidad` | Unidad, según la ruta. | 🔴 | — |
| `cmp_area` | Área, según la ruta. | 🔴 | — |
| `cmp_macroproceso` | Macroproceso, según la ruta. | 🔴 | — |

## 3. Descripción del plan

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `List_rows_present_in_a_table` | Lee Planes de Acción del Excel principal. | 🟡 | **Falta paginación:** por defecto trae 256 filas. |
| `filtrar_plan_por_codigo_pa` | Busca el plan por código. | 🔴 | — |
| `cmp_descripcion_pa` | Descripción del plan, o "No encontrado en Mapa de Riesgos". | 🟢 | Texto de "no encontrado". |

## 4. Registro y aviso

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `crear_link_archivo_sustento` | Crea enlace al archivo: edición, toda la organización. | 🟢 | Permiso. |
| `add_row_bitacora_sustentos` | Agrega la fila en `Bitacora_Sustentos_PA.xlsx`. | 🟢 | Para columna nueva: primero en Excel, luego aquí. Renombrar columnas en Excel lo rompe. |
| `get_metadata_bitacora_sustentos` | Obtiene el ID de la bitácora. | 🔴 | — |
| `crear_link_bitacora_sustentos` | Crea enlace a la bitácora: edición, toda la organización. | 🟢 | Permiso. |
| `send_email_aviso_sustento_cargado` | Avisa a RO: quién, cuándo, plan, archivo y enlaces (hoy a cuenta de prueba). | 🟢 | Destinatario y texto. |

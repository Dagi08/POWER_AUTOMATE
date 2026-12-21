# Acciones una por una – "RO - Resumen cierre de sustentos de Planes de Acción"

77 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio y búsqueda del JSON

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca todos los días a las 17:00. | 🟢 | Debe correr después de Recordatorios (08:00). |
| `cmp_fecha_hoy` | Fecha de hoy en `yyyy-MM-dd`. | 🔴 | — |
| `cmp_fecha_mes_evaluado` | Último día del mes anterior a hoy. | 🟡 | **No cuadra con el calendario de último día hábil.** |
| `cmp_anio_evaluado` | Año de esa fecha. | 🔴 | — |
| `cmp_mes_num_evaluado` | Número de mes. | 🔴 | — |
| `cmp_mes_texto_evaluado` | Nombre del mes. | 🔴 | — |
| `cmp_nombre_json_esperado` | Arma el nombre del JSON que buscará. | 🟡 | Debe ser igual al que crea Seguimiento. |
| `get_json_historico_recordatorios` | Lista los archivos de `Historico`. | 🔴 | — |
| `fil_json_esperado_historico` | Busca el del mes. | 🟡 | — |
| `var_planes_esperados` | Lista vacía: planes que debían tener sustento. | 🔴 | — |
| `var_resumen_pa` | Lista vacía: resultado por plan. | 🔴 | — |
| `var_detalle_archivos` | Lista vacía: archivos encontrados. | 🔴 | — |
| `var_html_pendientes` | Texto de la tabla de planes sin sustento. | 🔴 | — |
| `var_html_resumen_pa` | Texto de la tabla principal. | 🔴 | — |
| `var_html_detalle_archivos` | Texto de la tabla de archivos. | 🔴 | — |
| `cond_existe_json_esperado_historico` | Si encontró el JSON sigue; si no, termina sin avisar. | 🟡 | Aquí se podría agregar una alerta. |
| `get_contenido_json_cierre` | Lee el JSON. | 🔴 | — |
| `cmp_json_cierre` | Lo convierte en datos. | 🔴 | — |
| `cond_json_corresponde_cierre_hoy` | Continúa si hoy es la fecha de corte y no se envió antes. | 🟡 | — |

## 2. Planes esperados

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `loop_destinatarios_json_cierre` | Repite por cada responsable. | 🔴 | — |
| `loop_planes_esperados_destinatario` | Repite por cada plan suyo. | 🔴 | — |
| `append_plan_esperado` | Agrega el plan a la lista de esperados. | 🟡 | — |
| `get_tbl_bitacora_sustentos` | Lee la bitácora. Solo alimenta un filtro que no llega al correo. | 🟡 | — |
| `get_tbl_planes_de_accion` | Lee Planes de Acción para la descripción. | 🟡 | **Falta paginación:** por defecto trae 256 filas. |

## 3. Revisión de cada carpeta

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `loop_planes_esperados_resumen` | Repite por cada plan esperado. | 🔴 | — |
| `fil_link_sustento_pa_actual` | Busca el enlace de su carpeta en el JSON. | 🔴 | — |
| `cmp_url_sustento_pa` | Enlace de la carpeta. | 🔴 | — |
| `cmp_ruta_sustento_pa` | Ruta de la carpeta. | 🔴 | — |
| `cmp_ruta_sustento_pa_folderpath` | Quita `/Documentos Compartidos` de la ruta para poder consultarla. | 🔴 | — |
| `cond_existe_ruta_sustento_pa` | Continúa si hay ruta. | 🔴 | — |
| `get_archivos_actuales_carpeta_pa` | Lista los archivos de la carpeta. | 🔴 | — |
| `fil_archivos_actuales_validos_pa` | Quita temporales (`~$`, `.tmp`, `thumbs.db`). | 🟢 | Aquí se podría contar solo PDF o archivos del mes. |
| `cmp_cantidad_archivos_reales_pa` | Cuenta los archivos. No se usa después. | 🟡 | Se puede eliminar. |
| `loop_archivos_pa_encontrados` | Repite por cada archivo. | 🔴 | — |
| `append_detalle_archivo` | Guarda archivo, usuario y fecha. Alimenta el total de archivos. | 🟡 | — |
| `cmp_cantidad_archivos_pa` | Cantidad final; 0 si no hay carpeta. | 🔴 | — |
| `fil_archivos_bitacora_por_pa` | Busca el plan en la bitácora. No se usa después. | 🟡 | Se puede eliminar. |
| `fil_plan_accion_por_codigo` | Busca el plan en el Excel. | 🔴 | — |
| `cmp_descripcion_pa_cierre` | Obtiene su descripción. | 🔴 | — |
| `cmp_estado_sustento_pa` | Con 0 archivos: "Sin Sustento". Con 1 o más: "Con Sustento". | 🟢 | Es la regla de cumplimiento. Si cambias los textos, cambia también los filtros de abajo. |
| `append_resumen_pa` | Guarda el resultado del plan. | 🟡 | — |

## 4. Totales

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `fil_pa_sin_sustento` | Planes sin sustento. | 🔴 | — |
| `fil_pa_con_sustento` | Planes con sustento. | 🔴 | — |
| `fil_pa_vencidos` | Planes vencidos. | 🔴 | — |
| `fil_pa_pendientes_estado` | Planes pendientes. | 🔴 | — |
| `fil_pa_vencidos_con_sustento` | Vencidos con sustento. | 🔴 | — |
| `fil_pa_vencidos_sin_sustento` | Vencidos sin sustento. | 🔴 | — |
| `fil_pa_pendientes_con_sustento` | Pendientes con sustento. | 🔴 | — |
| `fil_pa_pendientes_sin_sustento` | Pendientes sin sustento. | 🔴 | — |
| `cmp_total_vencidos` | Cuenta vencidos. | 🔴 | — |
| `cmp_vencidos_con_sustento` | Cuenta vencidos con sustento. | 🔴 | — |
| `cmp_vencidos_sin_sustento` | Cuenta vencidos sin sustento. | 🔴 | — |
| `cmp_total_pendientes` | Cuenta pendientes. | 🔴 | — |
| `cmp_pendientes_con_sustento` | Cuenta pendientes con sustento. | 🔴 | — |
| `cmp_pendientes_sin_sustento` | Cuenta pendientes sin sustento. | 🔴 | — |
| `fil_pa_con_multiples_archivos` | Planes con más de un archivo. | 🟡 | Solo sirve para un total que no llega al correo. |
| `cmp_total_pa_esperados` | Total de planes. | 🔴 | — |
| `cmp_total_pa_con_sustento` | Total con sustento. | 🔴 | — |
| `cmp_total_pa_sin_sustento` | Total sin sustento. | 🔴 | — |
| `cmp_total_pa_multiples_sustentos` | Total con varios archivos. No llega al correo. | 🟡 | — |
| `cmp_total_archivos_cargados` | Total de archivos. | 🔴 | — |
| `cmp_porcentaje_cumplimiento` | Con sustento ÷ total, sin decimales. | 🟢 | Fórmula del indicador. |
| `cmp_pct_vencidos_con_sustento` | Porcentaje de vencidos con sustento. | 🟢 | Fórmula. |
| `cmp_pct_pendientes_con_sustento` | Porcentaje de pendientes con sustento. | 🟢 | Fórmula. |
| `cmp_fecha_corte_resumen_formato` | Fecha de corte en `dd/MM/yyyy`. | 🟢 | Formato. |

## 5. Tablas y correo

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `loop_html_pa_pendientes` | Repite por cada plan sin sustento. | 🟡 | Esta tabla no se incluye en el correo. |
| `append_html_pa_pendiente` | Escribe una fila de esa tabla. | 🟡 | No llega al correo. |
| `loop_html_resumen_pa` | Repite por cada plan. | 🔴 | — |
| `append_html_resumen_pa` | Escribe una fila de la tabla principal. | 🟢 | Para agregar o quitar columnas: aquí y en `cmp_html_tabla_resumen_pa`. |
| `loop_html_detalle_archivos` | Repite por cada archivo. | 🟡 | Esta tabla no se incluye en el correo. |
| `append_html_detalle_archivo` | Escribe una fila de esa tabla. | 🟡 | No llega al correo. |
| `cmp_html_tabla_pendientes` | Arma la tabla de planes sin sustento. No se usa. | 🟡 | Para mostrarla, insertarla en el cuerpo del correo. |
| `cmp_html_tabla_resumen_pa` | Arma la tabla principal con sus encabezados. | 🟢 | Encabezados. |
| `cmp_html_tabla_detalle_archivos` | Arma la tabla de archivos. No se usa. | 🟡 | Para mostrarla, insertarla en el cuerpo del correo. |
| `send_email_resumen_cierre_sustentos` | Envía el resumen (hoy a cuenta de prueba). | 🟢 | Destinatario y texto. |
| `cmp_json_actualizado_resumen_cierre` | Marca `resumen_cierre_enviado = true`. | 🔴 | — |
| `update_json_resumen_cierre` | Guarda el JSON. Evita reenviar. | 🔴 | — |

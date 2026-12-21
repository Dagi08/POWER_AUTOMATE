# Acciones una por una – "RO - Seguimiento mensual de Planes de Acción"

121 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio y variables

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca el flujo todos los días a las 08:00 (hora Lima). | 🟢 | Hora y frecuencia. |
| `var_fin_mes` | Último día del mes anterior. Es la fecha de corte: un plan con fecha hasta ese día está vencido. | 🟡 | Cambiarla modifica qué planes salen vencidos y el nombre del JSON. |
| `var_mes_texto` | Nombre del mes anterior en español ("noviembre"). | 🟡 | Se usa en correos, nombre del Excel y nombre del JSON. |
| `var_anio` | Año del mes anterior. | 🟡 | Igual que el mes. |
| `var_fecha_envio_inicial` | Fecha de hoy. Solo queda registrada en el JSON. | 🟡 | — |
| `var_fecha_recordatorio_3` | Fecha del primer recordatorio: hoy + 3 días (viernes +5, sábado +4). | 🟢 | Aquí se cambian los días. El formato debe ser `yyyy-MM-dd`; hoy no lo es y por eso no se envía. |
| `var_fecha_recordatorio_5` | Fecha del último recordatorio: hoy + 7 días (sábado +6, domingo +5). También sirve como fecha de corte del resumen. | 🟢 | Aquí se cambian los días. Mismo problema de formato. |
| `var_fecha_plazo` | Plazo que se muestra en los correos. Igual al último recordatorio. | 🟢 | Si cambias el último recordatorio, cambia también esta. |
| `var_control_recordatorios` | Lista vacía donde se guarda un registro por responsable para el JSON. | 🔴 | — |
| `var_planes_all` | Lista vacía donde se guardan los planes con correos de responsable y dueño. | 🔴 | — |
| `var_duenos_unicos` | No se usa. | 🟡 | Se puede eliminar. |
| `var_html_fechas` | No se usa. | 🟡 | Se puede eliminar. |
| `var_html_vencidos` | Texto donde se arma el detalle de vencidos del correo. | 🔴 | — |
| `var_html_pendientes` | Texto donde se arma el detalle de pendientes del correo. | 🔴 | — |
| `var_planes_excel` | Lista vacía de planes que irán a los Excel por unidad. | 🔴 | — |
| `var_links_excel_unidades` | Lista vacía de enlaces a cada Excel y carpeta de unidad. | 🔴 | — |
| `var_html_links_excel` | Texto donde se arman los enlaces del correo. | 🔴 | — |
| `var_links_sustentos_pa` | Lista vacía de enlaces a la carpeta de cada plan. La usa el resumen de cierre. | 🔴 | — |

## 2. ¿Hoy toca ejecutar? Lectura de Excel

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_es_primer_dia_habil_mes` | Compara hoy con el **último** día hábil del mes (el nombre quedó antiguo). Si coincide sigue; si no, termina. | 🟢 | Aquí se cambia el día de envío. No considera feriados. |
| `get_tbl_planes` | Lee la hoja Planes de Acción de `Mapa de Riesgos principal.xlsx`. | 🔴 | Si mueven o renombran el archivo, se corrige aquí. |
| `get_tbl_riesgos` | Lee la hoja Mapa de Riesgos del mismo archivo. | 🔴 | — |
| `get_tbl_directorio` | Lee la hoja Diccionario (nombre y correo). | 🔴 | — |
| `fil_planes_activos` | Deja planes con estado y fecha aprobada, excepto Implementado y Desestimado. | 🟢 | Aquí se decide qué planes entran. |
| `sel_riesgos_map` | Se queda con dos columnas: Proceso y Dueño del Proceso. | 🟡 | Depende del nombre exacto de las columnas. |
| `sel_directorio_map` | Se queda con nombre (en minúsculas, sin espacios extremos) y correo. | 🟡 | — |

## 3. Por cada plan activo

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `loop_planes_accion` | Repite los pasos siguientes por cada plan. | 🔴 | — |
| `cmp_fecha_evaluacion_plan` | Elige la fecha: sin reprogramaciones usa la aprobada; con reprogramaciones, la de compromiso. | 🟡 | Es regla de negocio. |
| `cmp_estado_vencimiento_plan` | Marca SIN_FECHA, VENCIDO (fecha hasta el corte) o PENDIENTE. | 🟡 | No cambies los textos: se usan más adelante y en el resumen de cierre. |
| `cond_plan_para_excel` | Continúa si el plan está vencido o pendiente. | 🟡 | — |
| `append_plan_excel` | Agrega el plan a la lista para Excel con todos sus datos y su estado en texto. | 🟡 | El Office Script recibe estos campos; agregar uno exige revisar el script y la plantilla. |
| `cmp_responsable_plan` | Toma el responsable; si está vacío pone SIN_RESPONSABLE. | 🔴 | — |
| `fil_riesgo_del_proceso` | Busca en Mapa de Riesgos el proceso del plan. | 🔴 | — |
| `fil_directorio_responsable_plan` | Busca al responsable en el Diccionario por nombre exacto. | 🔴 | — |
| `cmp_correo_responsable_plan` | Obtiene el correo del responsable, o vacío. | 🔴 | — |
| `cmp_dueno_proceso` | Obtiene el dueño del proceso, o SIN_DUENO. Toma la primera fila encontrada. | 🟡 | Si un proceso tiene varios dueños, solo usa el primero. |
| `fil_directorio_dueno_proceso` | Busca al dueño en el Diccionario. | 🔴 | — |
| `cmp_correo_dueno_proceso` | Obtiene el correo del dueño, o vacío. | 🔴 | — |
| `append_plan_con_responsable_y_dueno` | Agrega el plan a `var_planes_all` con correos, estado y fecha. | 🟡 | Estos campos viajan al JSON y los lee el resumen de cierre. Puedes agregar; no renombrar. |

## 4. Validación de datos

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `scp_validar_datos_criticos` | Bloque que agrupa las validaciones. | 🟢 | Aquí se agrega una validación nueva. |
| `fil_error_sin_correo_responsable` | Busca planes sin correo de responsable. | 🟡 | — |
| `fil_error_sin_responsable` | Busca planes sin responsable. | 🟡 | — |
| `fil_error_sin_fecha_evaluacion` | Busca planes sin fecha. | 🟡 | — |
| `fil_error_sin_grupo_excel` | Busca planes sin macroproceso, área o unidad. | 🟡 | No detecta el valor "0". |
| `fil_error_sin_cod_plan` | Busca planes sin código. | 🟡 | — |
| `fil_error_sin_correo_dueno` | Busca planes sin correo de dueño. | 🟡 | — |
| `cmp_total_errores_validacion` | Suma todos los errores. | 🟡 | Si agregas una validación, súmala aquí. |
| `cond_existen_errores_validacion` | Con 1 error o más: alerta y termina. Sin errores: continúa. | 🟡 | — |
| `send_email_alerta_validacion` | Envía la alerta con el conteo de errores (hoy solo a lpalacios). | 🟢 | Destinatario y texto. |
| `Terminate` | Detiene el flujo con estado Cancelado. | 🟡 | Si se quita, enviaría correos con datos incompletos. |

## 5. Excel y carpetas por unidad

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `sel_grupos_excel` | Extrae macroproceso, área y unidad de cada plan. | 🔴 | — |
| `fil_grupos_excel_validos` | Quita los grupos con algún dato vacío. | 🔴 | — |
| `cmp_grupos_excel_unicos` | Quita repetidos. | 🔴 | — |
| `loop_grupos_excel` | Repite los pasos siguientes por cada unidad. | 🟡 | Dura cerca de 50 min, en gran parte por la espera de 60 s. |
| `fil_planes_por_grupo_excel` | Toma los planes de esa unidad. | 🔴 | — |
| `cond_grupo_tiene_planes` | Continúa si la unidad tiene planes. | 🔴 | — |
| `cmp_nombre_macroproceso_limpio` | Quita del nombre los caracteres que SharePoint no permite. | 🔴 | — |
| `cmp_nombre_area_limpio` | Lo mismo para el área. | 🔴 | — |
| `cmp_nombre_unidad_limpio` | Lo mismo para la unidad. | 🔴 | — |
| `cmp_nombre_archivo_excel_grupo` | Arma el nombre: `Seguimiento Planes - <Unidad> - <mes> <año>.xlsx`. | 🟢 | Conserva `.xlsx`. |
| `cmp_ruta_carpeta_unidad` | Arma la ruta de la carpeta de la unidad. | 🟡 | Si cambia, hay que cambiar también las 5 acciones que crean carpetas y la ruta del script. |
| `crear_carpeta_macroproceso` | Crea la carpeta del macroproceso. | 🟡 | — |
| `crear_carpeta_area` | Crea la carpeta del área. | 🟡 | — |
| `crear_carpeta_unidad` | Crea la carpeta de la unidad. | 🟡 | — |
| `crear_carpeta_sustentos_pa` | Crea la carpeta `Sustentos PA`. | 🔴 | La bitácora busca este nombre exacto. |
| `loop_pa_sustentos` | Repite por cada plan de la unidad. | 🔴 | — |
| `crear_carpeta_pa_sustento` | Crea la carpeta con el código del plan. | 🔴 | La bitácora obtiene el código de este nombre. |
| `get_metadata_carpeta_pa_sustento` | Obtiene el ID de esa carpeta. | 🔴 | — |
| `crear_link_carpeta_pa_sustento` | Crea su enlace: edición, toda la organización. | 🟢 | Aquí se cambia el permiso. |
| `Append_to_array_variable` | Guarda ruta y enlace del plan en `var_links_sustentos_pa`. | 🔴 | — |
| `get_metadata_plantilla_excel_sp` | Consulta datos de `Seguimiento-Plantilla.xlsx`. | 🟡 | Falla si la plantilla no existe. |
| `get_contenido_plantilla_excel_sp` | Lee el contenido de la plantilla. | 🟡 | Para cambiar el diseño del Excel, edita la plantilla en SharePoint. |
| `Get_file_metadata_using_path` | Revisa si ya existe el Excel de este mes. | 🔴 | — |
| `Condition` | Si existe, lo borra. | 🟡 | Si la unidad ya lo llenó, se pierde lo escrito. |
| `Delete_file` | Borra el Excel existente. | 🟡 | Igual que la anterior. |
| `crear_excel_grupo_desde_plantilla` | Crea el Excel de la unidad a partir de la plantilla. | 🔴 | — |
| `delay_esperar_archivo_excel_grupo` | Espera 60 segundos a que SharePoint libere el archivo. | 🟡 | Bajarla acelera el flujo, pero puede fallar el script. Probar antes. |
| `get_file_metadata_excel_unidad_sp` | Obtiene el ID del Excel nuevo. | 🔴 | — |
| `run_script_actualizar_excel_unidad` | Ejecuta el Office Script que escribe los planes en el Excel. | 🔴 | Qué se escribe y en qué celda se cambia en el script, no aquí. |
| `crear_link_excel_unidad_sp` | Crea enlace al Excel: edición, toda la organización. | 🟢 | Permiso. |
| `get_metadata_sustentos_pa_sp` | Obtiene el ID de `Sustentos PA`. | 🔴 | — |
| `crear_link_sustentos_pa_sp` | Crea enlace a `Sustentos PA`: edición, toda la organización. | 🟢 | Permiso. |
| `append_link_excel_grupo` | Guarda los enlaces de la unidad para el correo. | 🔴 | — |

## 6. Correo por responsable

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `sel_correos_responsables` | Extrae los correos de responsables. Se ejecuta aunque falle el bloque de Excel, así que podrían salir correos sin algún enlace. | 🔴 | — |
| `fil_correos_responsables_validos` | Quita los vacíos. | 🔴 | — |
| `cmp_correos_responsables_unicos` | Quita repetidos: un correo por persona. | 🔴 | — |
| `loop_responsables` | Repite por cada responsable. | 🔴 | — |
| `reset_html_links_excel` | Limpia los enlaces del responsable anterior. | 🔴 | — |
| `reset_html_pendientes` | Limpia los pendientes del anterior. | 🔴 | — |
| `reset_html_vencidos` | Limpia los vencidos del anterior. | 🔴 | — |
| `fil_planes_por_responsable` | Toma los planes de esa persona. | 🔴 | — |
| `sel_unidades_responsable` | Extrae sus unidades. | 🔴 | — |
| `fil_unidades_responsable_validas` | Quita las vacías. | 🔴 | — |
| `cmp_unidades_responsable_unicas` | Quita repetidas. | 🔴 | — |
| `loop_unidades_responsable` | Repite por cada unidad suya. | 🔴 | — |
| `fil_link_excel_por_unidad` | Busca los enlaces de la unidad, solo por nombre. | 🟡 | Dos áreas con unidad del mismo nombre pueden confundirse. |
| `Append_to_string_variable` | Agrega al correo "Unidad: Excel de seguimiento, Carpeta de sustentos". | 🟢 | Texto visible. |
| `sel_correos_duenos_cc` | Extrae los correos de dueños de proceso. | 🟡 | — |
| `fil_correos_duenos_cc_validos` | Quita vacíos y al propio responsable. | 🟡 | — |
| `cmp_correos_duenos_cc_unicos` | Quita repetidos. | 🔴 | — |
| `cmp_correos_duenos_cc_texto` | Une los correos con `;` para el CC. | 🟢 | Aquí se puede sumar una copia fija. |
| `fil_planes_vencidos` | Separa los vencidos. | 🔴 | — |
| `sel_fechas_planes_vencidos` | Extrae sus fechas. | 🔴 | — |
| `cmp_fechas_planes_vencidos_unicas` | Quita fechas repetidas. | 🔴 | — |
| `loop_fechas_planes_vencidos` | Repite por cada fecha. | 🔴 | — |
| `fil_planes_vencidos_por_fecha` | Toma los vencidos de esa fecha. | 🔴 | — |
| `append_html_planes_vencidos_por_fecha` | Escribe "N vencido(s) el dd/MM/yyyy". | 🟢 | Texto. |
| `fil_planes_pendientes` | Separa los pendientes. | 🔴 | — |
| `sel_fechas_planes_pendientes` | Extrae sus fechas. | 🔴 | — |
| `cmp_fechas_planes_pendientes_unicas` | Quita fechas repetidas. | 🔴 | — |
| `loop_fechas_planes_pendientes` | Repite por cada fecha. | 🔴 | — |
| `fil_planes_pendientes_por_fecha` | Toma los pendientes de esa fecha. | 🔴 | — |
| `append_html_planes_pendientes_por_fecha` | Escribe "N pendiente(s) con fecha dd/MM/yyyy". | 🟢 | Texto. |
| `send_email_seguimiento_planes` | Envía el correo principal. Para: responsable. CC: dueños de proceso. | 🟢 | Asunto, texto, destinatarios. **Está configurado para enviar a personas reales.** |
| `append_control_recordatorio_responsable` | Guarda a quién se envió, sus planes y enlaces, para el JSON. | 🟡 | No renombrar campos: `to`, `cc`, `responsable`, `planes`, `links_html`. |

## 7. JSON de control

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `crear_carpeta_control_recordatorios` | Crea la carpeta `Control Recordatorios`. | 🔴 | — |
| `crear_carpeta_historico_recordatorios` | Crea la subcarpeta `Historico`. | 🔴 | — |
| `cmp_nombre_json_recordatorios` | Arma `control_recordatorios_<año>_<MM>_<mes>.json`. | 🔴 | El resumen de cierre busca este nombre. |
| `cmp_contenido_json_recordatorios` | Arma el contenido: periodo, fechas, estado ACTIVO, destinatarios y enlaces. | 🟡 | Se puede agregar un campo; no renombrar. |
| `get_metadata_json_recordatorios_existente_sp` | Revisa si ya existe el JSON del mes. Si no existe marca error: está previsto y el flujo sigue. | 🔴 | — |
| `delete_json_recordatorios_existente_sp` | Borra el existente. | 🔴 | — |
| `crear_json_control_recordatorios_sp` | Guarda el JSON nuevo. | 🔴 | — |

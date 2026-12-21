# Acciones una por una – "RO - Seguimiento mensual de KRIs"

60 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio y variables

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `Recurrence` | Arranca todos los días a las 08:00. | 🟢 | Hora. |
| `var_fecha_hoy` | Fecha de hoy en `yyyy-MM-dd`. | 🔴 | — |
| `var_fecha_envio_inicial` | Fecha de hoy, para el JSON. | 🔴 | — |
| `var_primer_dia_habil_mes` | Primer día hábil: si el 1 es sábado, día 3; si es domingo, día 2. | 🟢 | Aquí se cambia el día de envío. No considera feriados. |
| `var_fecha_base_proceso` | Hoy menos un mes. Define el periodo que se solicita. | 🟡 | Afecta correos y nombre del JSON. |
| `var_mes_texto_proceso` | Nombre del mes del periodo. | 🔴 | — |
| `var_mes_numero_proceso` | Número del mes del periodo. | 🔴 | — |
| `var_anio_proceso` | Año del periodo. | 🔴 | — |
| `var_fecha_recordatorio_3` | Primer recordatorio: hoy + 3 días (miércoles a viernes +5, sábado +4). | 🟢 | Aquí se cambian los días. El formato debe pasar a `yyyy-MM-dd`. |
| `var_fecha_recordatorio_5` | Último recordatorio: hoy + 7 días (sábado +6, domingo +5). | 🟢 | Igual que la anterior. |
| `var_fecha_corte_resumen` | Fecha del resumen de cierre. Igual al último recordatorio. | 🟢 | Mantenerla igual al último recordatorio. Formato `yyyy-MM-dd`. |
| `var_fecha_plazo` | Plazo que se muestra en los correos. | 🟢 | Si cambian los días, cambiarla también. Mantener `dd/MM/yyyy`. |
| `var_mes_texto_carpeta` | Nombre del mes **actual**, para la carpeta. | 🟡 | Un mes después del periodo solicitado: confirmar con RO. |
| `var_mes_numero_carpeta` | Número del mes actual, para la carpeta. | 🟡 | — |
| `var_anio_carpeta` | Año actual, para la carpeta. | 🟡 | — |
| `var_control_recordatorios_kri` | Lista vacía de registros para el JSON. | 🔴 | — |

## 2. ¿Hoy toca ejecutar? Lectura del maestro

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cond_es_primer_dia_habil` | Continúa si hoy es el primer día hábil **o** `true = true`: siempre continúa. | 🟢 | **Quitar la fila `true = true` antes de encender.** |
| `List_rows_present_in_a_table` | Lee `Maestro_KRIs.xlsx`. | 🔴 | Sin paginación: por defecto trae 256 filas. |
| `fil_kri_activos` | Deja KRIs ACTIVOS y MENSUALES con correo, área, código y evidencias. | 🟢 | Aquí se decide qué KRIs entran. |
| `loop_kri_activos` | Repite los pasos siguientes por cada fila del maestro. | 🔴 | — |

## 3. Carpetas

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_carpeta_area_kri` | Nombre de la carpeta de área: `1. Seguros`. | 🔴 | La bitácora obtiene el código de este nombre. |
| `cmp_carpeta_mes_kri` | Nombre de la carpeta de mes: `12. Diciembre`. | 🔴 | La bitácora obtiene el mes de este nombre. |
| `cmp_ruta_sustentos_kri` | Ruta completa hasta `Sustentos`. | 🟡 | — |
| `crear_carpeta_anio_kri` | Crea la carpeta del año. | 🟡 | — |
| `crear_carpeta_area_kri` | Crea la carpeta del área. | 🟡 | — |
| `crear_carpeta_mes_kri` | Crea la carpeta del mes. | 🟡 | — |
| `crear_carpeta_sustentos_kri` | Crea la carpeta `Sustentos`. | 🔴 | La bitácora busca este nombre. |

## 4. Copia del formato del mes anterior

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_carpeta_mes_anterior_kri` | Nombre de la carpeta del mes anterior. | 🔴 | — |
| `cmp_ruta_mes_anterior_kri` | Ruta del mes anterior. | 🔴 | — |
| `cmp_ruta_mes_actual_kri` | Ruta del mes actual. | 🔴 | — |
| `Get_files_(properties_only)` | Lista archivos del mes anterior. | 🔴 | — |
| `fil_archivos_kri_mes_anterior` | Deja los que tienen `KRI` y `FORMATO` en el nombre, fuera de Sustentos. | 🟢 | Aquí se cambia qué archivo se copia. |
| `Apply_to_each` | Repite por cada archivo. | 🔴 | — |
| `Copy_file` | Lo copia al mes actual, **reemplazando** si existe. | 🟡 | Cambiar la opción de conflicto para no pisar un formato ya llenado. |

## 5. Caso especial: Seguros

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_cod_area_actual_kri` | Código de área sin espacios. | 🔴 | — |
| `cmp_area_actual_kri` | Nombre de área en mayúsculas. | 🔴 | — |
| `cmp_es_area_seguros_kri` | Verdadero si el código es 1 o el área es SEGUROS. | 🟡 | — |
| `cond_area_es_seguros_kri` | Solo para Seguros crea dos subcarpetas. | 🟡 | — |
| `crear_carpeta_sustentos_gps_kri` | Crea `Sustentos/GPS`. | 🔴 | — |
| `crear_carpeta_sustentos_seguros_kri` | Crea `Sustentos/Seguros`. | 🔴 | — |
| `get_metadata_carpeta_gps_kri` | ID de la carpeta GPS. | 🔴 | — |
| `crear_link_carpeta_gps_kri` | Enlace a GPS: edición, toda la organización. | 🟢 | Permiso. |
| `get_metadata_carpeta_seguros_kri` | ID de la carpeta Seguros. | 🔴 | — |
| `crear_link_carpeta_seguros_kri` | Enlace a Seguros: edición, toda la organización. | 🟢 | Permiso. |
| `cmp_url_sustentos_gps_kri` | Debería tener el enlace de GPS; tiene el de Seguros. | 🟢 | **Corregir:** usar `crear_link_carpeta_gps_kri`. |
| `cmp_url_sustentos_seguros_kri` | Debería tener el enlace de Seguros; tiene el de GPS. | 🟢 | **Corregir:** usar `crear_link_carpeta_seguros_kri`. |

## 6. Correo

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `get_metadata_carpeta_sustentos_kri` | ID de la carpeta `Sustentos`. | 🔴 | — |
| `crear_link_carpeta_sustentos_kri` | Enlace a `Sustentos`: edición, toda la organización. | 🟢 | Permiso. |
| `cmp_cc_kri` | Toma CORREOS_CC del maestro. Hoy se guarda en el JSON, pero ningún correo lo usa. | 🟡 | — |
| `cmp_html_evidencias_kri` | Convierte EVIDENCIAS en lista con viñetas. | 🟢 | El contenido se cambia en el maestro (Excel), separando con barra vertical. |
| `cmp_html_links_sustentos_kri` | Arma los enlaces: dos para Seguros, uno para las demás áreas. | 🟢 | Texto visible. |
| `append_control_recordatorio_kri` | Guarda área, responsable, correos, evidencias y enlaces para el JSON. | 🟡 | No renombrar campos. |
| `send_email_seguimiento_KRI` | Envía la solicitud de sustentos (hoy a 2 cuentas de prueba). | 🟢 | Destinatario, CC, asunto, texto. |

## 7. JSON de control

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_nombre_json_control_kri` | Arma `control_recordatorios_kri_<año>_<MM>_<mes>.json`. | 🔴 | Otros dos flujos buscan este nombre. |
| `get_json_control_kri_existente` | Lista los archivos de `Control Recordatorios`. | 🔴 | — |
| `fil_json_control_kri_existente` | Busca si ya existe el del mes. | 🔴 | — |
| `cond_existe_json_control_kri` | Si existe, lo borra. | 🔴 | — |
| `delete_json_control_kri_existente` | Borra el existente. | 🔴 | — |
| `cmp_json_control_recordatorios_kri` | Arma el contenido: periodo, fechas, estado y destinatarios. | 🟡 | Se puede agregar un campo; no renombrar. |
| `crear_json_control_recordatorios_kri` | Guarda el JSON. | 🔴 | — |

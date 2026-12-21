# Acciones una por una – "RO - Bitácora automática de sustentos de KRIs"

23 pasos, incluido el disparador, en orden de ejecución. Revisado el 21-dic-2026.

**¿Se puede modificar?** 🟢 Sí, es lo que normalmente se cambia · 🟡 Con cuidado, afecta otros pasos o es regla de negocio · 🔴 No tocar, es paso interno

Prefijos: `var_` variable · `cmp_` cálculo · `get_` lectura · `fil_` filtro · `sel_` elige columnas · `cond_` condición · `loop_` repetición · `append_` agrega a una lista o texto · `crear_` crea carpeta, archivo o enlace · `send_email_` correo

## 1. Inicio

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `When_a_file_is_created_(properties_only)` | Revisa cada minuto si hay archivos nuevos en `Seguimiento KRIs`. Corre una vez por archivo. | 🟢 | Intervalo. |
| `Condition` | Continúa si la ruta contiene `sustentos` y el nombre no contiene `.tmp`. | 🟡 | Aquí se agregaría la exclusión de `~$`. |

## 2. Datos del archivo

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `cmp_ruta_archivo_kri` | Ruta del archivo. | 🔴 | — |
| `cmp_nombre_archivo_kri` | Nombre del archivo. | 🔴 | — |
| `cmp_usuario_carga_kri` | Quién lo subió. | 🔴 | — |
| `cmp_correo_usuario_carga_kri` | Correo de quien lo subió. | 🔴 | — |
| `cmp_fecha_hora_carga_kri` | Fecha y hora en que corre el flujo (hora Lima). | 🟢 | Formato. |
| `cmp_anio_kri` | Año, según la ruta. | 🔴 | — |
| `cmp_carpeta_area_kri` | Carpeta de área: `1. Seguros`. | 🔴 | — |
| `cmp_cod_area_kri` | Código de área: `1`. | 🔴 | — |
| `cmp_area_kri` | Nombre de área: `Seguros`. | 🔴 | — |
| `cmp_carpeta_mes_kri` | Carpeta de mes: `12. Diciembre`. | 🔴 | — |
| `cmp_mes_kri` | Nombre del mes de la carpeta. | 🟡 | Si el periodo debe ser el mes anterior, se corrige aquí (y el año en `cmp_anio_kri`). |
| `cmp_tipo_sustento_kri` | Seguros, GPS o General, según la subcarpeta. | 🟢 | Aquí se agrega un tipo nuevo. |

## 3. Responsable

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `get_tbl_maestro_kri` | Lee `Maestro_KRIs.xlsx`. | 🔴 | — |
| `fil_area_maestro_kri` | Busca las filas del área por código. | 🟡 | — |
| `cmp_responsable_kri` | Responsable de la primera fila encontrada. | 🟡 | Si hay varios, solo toma uno. |
| `cmp_correo_responsable_kri` | Correo de esa misma fila. | 🟡 | — |

## 4. Registro y aviso

| Acción | Qué hace | Modificar | Qué cambiar / cuidado |
|---|---|---|---|
| `crear_link_archivo_sustento_kri` | Enlace al archivo: edición, toda la organización. | 🟢 | Permiso. |
| `add_row_bitacora_sustentos_kri` | Agrega la fila en `Bitacora_Sustentos_KRI.xlsx`. | 🟢 | Para columna nueva: primero en Excel, luego aquí. Renombrar columnas en Excel lo rompe. |
| `get_metadata_bitacora_sustentos_kri` | ID de la bitácora. | 🔴 | — |
| `crear_link_bitacora_sustentos_kri` | Enlace a la bitácora: edición, toda la organización. | 🟢 | Permiso. |
| `send_email_aviso_carga_sustento_kri` | Avisa a RO: quién, cuándo, área, tipo, archivo y enlaces (hoy a cuenta de prueba). | 🟢 | Destinatario y texto. |

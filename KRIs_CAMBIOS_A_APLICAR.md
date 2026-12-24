# Cambios a aplicar en los flujos de KRIs

*Preparado el 22-dic-2026 sobre las exportaciones del 22-dic (sin cambios respecto al 21-dic).*

## Cómo editar

1. Iniciar sesión en Power Automate con **riesgooperacional@mafperu.com** (las conexiones de los 4 flujos son de esa cuenta; con jlicla no se pueden guardar).
2. Abrir cada flujo en el **diseñador clásico**: agregar `?v3=false` al final de la URL de edición.
   - Seguimiento: `.../flows/eaabe0d1-9b4e-4337-8a48-dc5ac92bdb24?v3=false`
   - Recordatorios: `.../flows/7e15e989-011f-45ce-b389-dc08bbb7ce3a?v3=false`
   - Bitácora: `.../flows/68855d61-425c-479d-aed6-8ebc51d3987a?v3=false`
   - Resumen: `.../flows/505e0a1a-28c6-4d0f-a7b4-5c3e80cd4b76?v3=false`
   - Prefijo: `https://make.powerautomate.com/environments/Default-9a2bc5f0-580b-4178-aa35-836e9eb5b4e8`
3. Si al abrir aparece "Your browser has stored a copy of this flow…", **no recuperar** esa copia (es una edición de prueba descartada).
4. Para cambiar una expresión: clic en la ficha `fx` del campo → pestaña **Expression** → Ctrl+A → pegar la nueva → **Update**.
5. Para una condición completa: en la condición, **Edit in advanced mode** → pegar la expresión que empieza con `@`.
6. Guardar cada flujo y confirmar "Your flow is ready to go". Dejar los 4 **apagados** hasta probar.

Decisiones tomadas (22-dic):
- Correos de prueba a `jlicla@mafperu.com;lpalacios@mafperu.com`.
- **No** se cambia el mes de la carpeta (las áreas ya trabajan ahí manualmente).
- El formato del mes anterior **no reemplaza** un archivo que ya exista.
- Se completa el Resumen de KRIs.

Expresión común "fecha normalizada" (acepta `dd/MM/yyyy`, `yyyy-MM-dd` y `yyyy-MM-ddT00:00:00Z`). Donde aparezca `N(<campo>)` usar:

```
if(contains(string(X),'/'),formatDateTime(parseDateTime(string(X),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(X),0,10))
```

---

## 1. RO - Seguimiento mensual de KRIs

| # | Acción | Cambio |
|---|---|---|
| S1 | `cond_es_primer_dia_habil` | **Borrar la fila `true` is equal to `true`** (prueba). Queda solo `var_fecha_hoy = var_primer_dia_habil_mes`. Sin esto el flujo corre y envía correos todos los días. |
| S2 | `var_primer_dia_habil_mes` → Value | Reemplazar por la expresión S2 (salta el 1-ene feriado; el próximo primer día hábil sería vie 1-ene-2027). |
| S3 | `var_fecha_recordatorio_3` → Value | Cambiar el formato final `'dd/MM/yyyy'` por `'yyyy-MM-dd'` (expresión S3). |
| S4 | `var_fecha_recordatorio_5` → Value | Ídem: `'dd/MM/yyyy'` → `'yyyy-MM-dd'`. |
| S5 | `var_fecha_corte_resumen` → Value | Ídem: `'dd/MM/yyyy'` → `'yyyy-MM-dd'`. |
| — | `var_fecha_plazo` | **No tocar** (se muestra en los correos como `dd/MM/yyyy`). |
| S6 | `cond_area_es_seguros_kri` → `cmp_url_sustentos_gps_kri` | Inputs: `body('crear_link_carpeta_gps_kri')?['link']?['webUrl']` (hoy apunta a Seguros). |
| S7 | `cond_area_es_seguros_kri` → `cmp_url_sustentos_seguros_kri` | Inputs: `body('crear_link_carpeta_seguros_kri')?['link']?['webUrl']` (hoy apunta a GPS). |
| S8 | `Apply_to_each` → `Copy_file` | "If another file is already there": **Fail this action** (hoy: Replace). |
| S9 | `cmp_cod_area_actual_kri` | `...` → **Configure run after** → marcar **is successful** y **has failed** (para que siga aunque el formato ya exista). |
| S10 | `cmp_nombre_json_control_kri` | Configure run after → **is successful** y **has failed** (respaldo del S9). |
| S11 | `send_email_seguimiento_KRI` → To | `jlicla@mafperu.com;lpalacios@mafperu.com` (hoy dsuclle;lpalacios). |

**S2**
```
formatDateTime(addDays(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time')),if(equals(formatDateTime(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time')),'MM'),'01'),if(equals(dayOfWeek(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'))),5),3,if(equals(dayOfWeek(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'))),6),2,1)),if(equals(dayOfWeek(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'))),6),2,if(equals(dayOfWeek(startOfMonth(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'))),0),1,0)))),'yyyy-MM-dd')
```

**S3**
```
formatDateTime(addDays(variables('var_fecha_hoy'),if(or(equals(dayOfWeek(variables('var_fecha_hoy')),3),equals(dayOfWeek(variables('var_fecha_hoy')),4),equals(dayOfWeek(variables('var_fecha_hoy')),5)),5,if(equals(dayOfWeek(variables('var_fecha_hoy')),6),4,3))),'yyyy-MM-dd')
```

**S4 y S5** (misma expresión para las dos)
```
formatDateTime(addDays(variables('var_fecha_hoy'),if(equals(dayOfWeek(variables('var_fecha_hoy')),0),5,if(equals(dayOfWeek(variables('var_fecha_hoy')),6),6,7))),'yyyy-MM-dd')
```

Para probar este flujo fuera del primer día hábil hay que volver a poner temporalmente la fila `true = true`, ejecutarlo y quitarla. Ojo: crea carpetas y copia formatos en las carpetas reales.

---

## 2. RO - Recordatorios de sustentos de KRIs

| # | Acción | Cambio |
|---|---|---|
| R1 | `cond_enviar_recordatorio_3_kri` | Edit in advanced mode → expresión R1. Envía si hoy ≥ recordatorio 3 y hoy < recordatorio 5 (si un día no corre, se pone al día). |
| R2 | `cond_enviar_recordatorio_5_kri` | Edit in advanced mode → expresión R2. |
| R3 | `send_email_recordatorio_3_kri` → To | `jlicla@mafperu.com;lpalacios@mafperu.com` |
| R4 | `send_email_recordatorio_5_kri` → To | `jlicla@mafperu.com;lpalacios@mafperu.com` |

**R1**
```
@and(greaterOrEquals(ticks(outputs('cmp_fecha_hoy')),ticks(if(contains(string(outputs('cmp_json_kri')?['fecha_recordatorio_3']),'/'),formatDateTime(parseDateTime(string(outputs('cmp_json_kri')?['fecha_recordatorio_3']),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(outputs('cmp_json_kri')?['fecha_recordatorio_3']),0,10)))),less(ticks(outputs('cmp_fecha_hoy')),ticks(if(contains(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),'/'),formatDateTime(parseDateTime(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),0,10)))),equals(outputs('cmp_json_kri')?['recordatorio_3_enviado'],false),equals(outputs('cmp_json_kri')?['estado'],'ACTIVO'))
```

**R2**
```
@and(greaterOrEquals(ticks(outputs('cmp_fecha_hoy')),ticks(if(contains(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),'/'),formatDateTime(parseDateTime(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(outputs('cmp_json_kri')?['fecha_recordatorio_5']),0,10)))),equals(outputs('cmp_json_kri')?['recordatorio_5_enviado'],false),equals(outputs('cmp_json_kri')?['estado'],'ACTIVO'))
```

---

## 3. RO - Bitácora automática de sustentos de KRIs

| # | Acción | Cambio |
|---|---|---|
| B1 | `Condition` (la primera) | **Add row**: izquierda (Expression) `toLower(triggerOutputs()?['body/{FilenameWithExtension}'])`, operador **does not start with**, derecha `~$` (excluye temporales de Office). |
| B2 | `send_email_aviso_carga_sustento_kri` → To | `jlicla@mafperu.com;lpalacios@mafperu.com` (hoy dsuclle). |

---

## 4. RO - Resumen cierre de sustentos de KRIs (completar)

### 4.1 Ajustes

| # | Acción | Cambio |
|---|---|---|
| X1 | `Recurrence` | At these hours: **17** (hoy 8). Así corre después de que Recordatorios mueva el JSON a `Historico` y al final del último día de plazo. |
| X2 | `cond_enviar_resumen_cierre_kri` | Edit in advanced mode → expresión X2. |
| X3 | `var_html_archivos_cargados_kri` | Opcional: no se usa; se puede borrar. |

**X2**
```
@and(greaterOrEquals(ticks(outputs('cmp_fecha_hoy')),ticks(if(contains(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),'/'),formatDateTime(parseDateTime(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),0,10)))),equals(outputs('cmp_json_control_kri')?['resumen_cierre_enviado'],false))
```

### 4.2 Áreas distintas de Seguros

Dentro de `loop_destinatarios_json_kri` → `cond_area_seguros_resumen_kri` → rama **If no** (hoy vacía), agregar en este orden:

1. **Compose** `cmp_ruta_carpeta_general_resumen_kri`
   ```
   replace(replace(items('loop_destinatarios_json_kri')?['ruta_sustentos'],'/Documentos Compartidos',''),'/Documentos compartidos','')
   ```
2. **SharePoint – Get files (properties only)** `get_archivos_sustentos_general_kri`: Site `Riesgos No Financieros`, Library `Documentos`, Show advanced options → **Limit entries to folder** = salida de `cmp_ruta_carpeta_general_resumen_kri`.
3. **Filter array** `fil_archivos_validos_general_kri`: From `body('get_archivos_sustentos_general_kri')?['value']`, Edit in advanced mode:
   ```
   @and(not(startsWith(item()?['{FilenameWithExtension}'],'~$')),not(contains(toLower(item()?['{FilenameWithExtension}']),'.tmp')),not(equals(item()?['{IsFolder}'],true)))
   ```
4. **Increment variable** `var_total_esperados_kri` en 1.
5. **Condition** `cond_tiene_sustento_general_kri`: `length(body('fil_archivos_validos_general_kri'))` is greater than `0`.
   - **If yes**
     - Increment `var_total_con_sustento_kri` en 1.
     - Increment `var_total_archivos_kri` en `length(body('fil_archivos_validos_general_kri'))`.
     - **Append to string variable** `var_html_detalle_resumen_kri`:
       ```
       concat('<tr>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">',items('loop_destinatarios_json_kri')?['area'],'</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">General</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">',items('loop_destinatarios_json_kri')?['responsable'],'</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6; color:#107C10; font-weight:bold;">Con sustento</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6; text-align:center;">',string(length(body('fil_archivos_validos_general_kri'))),'</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;"><a href="',items('loop_destinatarios_json_kri')?['url_sustentos'],'" style="color:#C8102E; font-weight:bold; text-decoration:underline;">Ver carpeta</a></td>','</tr>')
       ```
   - **If no**
     - Increment `var_total_sin_sustento_kri` en 1.
     - **Append to string variable** `var_html_detalle_resumen_kri`:
       ```
       concat('<tr>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">',items('loop_destinatarios_json_kri')?['area'],'</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">General</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;">',items('loop_destinatarios_json_kri')?['responsable'],'</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6; color:#C8102E; font-weight:bold;">Sin sustento</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6; text-align:center;">0</td>','<td style="padding:9px 10px; border-bottom:1px solid #D9D9D6;"><a href="',items('loop_destinatarios_json_kri')?['url_sustentos'],'" style="color:#C8102E; font-weight:bold; text-decoration:underline;">Ver carpeta</a></td>','</tr>')
       ```

### 4.3 Correo y cierre

Dentro de `cond_enviar_resumen_cierre_kri` → **If yes**, **después** de `loop_destinatarios_json_kri` (fuera del loop), agregar:

1. **Compose** `cmp_html_resumen_kri`:
   ```
   concat('<div style="font-family:Arial,sans-serif; font-size:14px; color:#333333;">','<p>Estimados,</p>','<p>Se comparte el resumen de carga de sustentos de KRI del periodo <b>',outputs('cmp_json_control_kri')?['periodo'],'</b>, con corte al <b>',formatDateTime(if(contains(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),'/'),formatDateTime(parseDateTime(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),'es-PE','dd/MM/yyyy'),'yyyy-MM-dd'),substring(string(outputs('cmp_json_control_kri')?['fecha_corte_resumen']),0,10)),'dd/MM/yyyy'),'</b>.</p>','<table style="border-collapse:collapse; margin:10px 0 18px 0;">','<tr><td style="padding:6px 12px; border:1px solid #D9D9D6;">Carpetas esperadas</td><td style="padding:6px 12px; border:1px solid #D9D9D6; text-align:center;"><b>',string(variables('var_total_esperados_kri')),'</b></td></tr>','<tr><td style="padding:6px 12px; border:1px solid #D9D9D6;">Con sustento</td><td style="padding:6px 12px; border:1px solid #D9D9D6; text-align:center; color:#107C10;"><b>',string(variables('var_total_con_sustento_kri')),'</b></td></tr>','<tr><td style="padding:6px 12px; border:1px solid #D9D9D6;">Sin sustento</td><td style="padding:6px 12px; border:1px solid #D9D9D6; text-align:center; color:#C8102E;"><b>',string(variables('var_total_sin_sustento_kri')),'</b></td></tr>','<tr><td style="padding:6px 12px; border:1px solid #D9D9D6;">% con sustento</td><td style="padding:6px 12px; border:1px solid #D9D9D6; text-align:center;"><b>',if(greater(variables('var_total_esperados_kri'),0),string(div(mul(variables('var_total_con_sustento_kri'),100),variables('var_total_esperados_kri'))),'0'),'%</b></td></tr>','<tr><td style="padding:6px 12px; border:1px solid #D9D9D6;">Archivos cargados</td><td style="padding:6px 12px; border:1px solid #D9D9D6; text-align:center;"><b>',string(variables('var_total_archivos_kri')),'</b></td></tr>','</table>','<table style="border-collapse:collapse; width:100%;">','<tr style="background:#C8102E; color:#FFFFFF;"><th style="padding:9px 10px; text-align:left;">Área</th><th style="padding:9px 10px; text-align:left;">Tipo</th><th style="padding:9px 10px; text-align:left;">Responsable</th><th style="padding:9px 10px; text-align:left;">Estado</th><th style="padding:9px 10px;">N° archivos</th><th style="padding:9px 10px; text-align:left;">Carpeta</th></tr>',variables('var_html_detalle_resumen_kri'),'</table>','<p style="margin-top:18px; font-size:12px; color:#777777;">Correo generado automáticamente por Power Automate – Riesgo Operacional.</p>','</div>')
   ```
2. **Office 365 Outlook – Send an email (V2)** `send_email_resumen_cierre_kri`:
   - To: `jlicla@mafperu.com;lpalacios@mafperu.com`
   - Subject (expression): `concat('Resumen cierre de sustentos KRI - ', outputs('cmp_json_control_kri')?['periodo'])`
   - Body: salida de `cmp_html_resumen_kri` (en modo código `</>` o como contenido dinámico).
   - Conexión: la de riesgooperacional@mafperu.com.
3. **Compose** `cmp_json_kri_actualizado_resumen`:
   ```
   setProperty(outputs('cmp_json_control_kri'),'resumen_cierre_enviado',true)
   ```
4. **SharePoint – Update file** `update_json_kri_resumen_cierre`: Site `Riesgos No Financieros`, File Identifier (expression) `first(body('fil_json_control_periodo_kri'))?['{Identifier}']`, File Content (expression) `string(outputs('cmp_json_kri_actualizado_resumen'))`.

---

## Cómo probar después (con correos a jlicla y lpalacios)

1. **Bitácora:** encender, subir un archivo a una carpeta `Seguimiento KRIs/<año>/<área>/<mes>/Sustentos` → fila en `Bitacora_Sustentos_KRI.xlsx` + correo. Apagar o dejar encendida.
2. **Recordatorios / Resumen:** subir un JSON de prueba `control_recordatorios_kri_2026_11_noviembre.json` (con 1–2 destinatarios) a `Control Recordatorios` con `fecha_recordatorio_3` = hoy y `fecha_recordatorio_5` futura → Run → "Recordatorio 1". Luego con `fecha_recordatorio_5` = hoy → "Último recordatorio" y el JSON pasa a `Historico`. Después Run del Resumen (corte = hoy) → correo de resumen. Borrar los JSON de prueba al terminar.
3. **Seguimiento:** solo con `true = true` temporal (ver S1); crea carpetas y copia formatos en las carpetas reales.

---

## Estado de aplicación (23-dic-2026)

Los flujos originales de KRIs no se pueden guardar: su creador ya no existe en el directorio de la organización ("flow's owner can't be found"). Por eso se crearon copias **v2** (Save As) a nombre de riesgooperacional@mafperu.com y los cambios se aplicaron sobre ellas. Los originales quedan **apagados y sin tocar** como respaldo.

| Flujo v2 | ID | Cambios | Estado |
|---|---|---|---|
| RO - Bitácora automática de sustentos de KRIs v2 | e7226dba-479e-441c-8df9-703bbffa8276 | B1, B2 | Guardado, OFF |
| RO - Recordatorios de sustentos de KRIs v2 | 3502343f-0731-4324-b90b-c50bcc4cda81 | R1–R4 | Guardado, OFF |
| RO - Seguimiento mensual de KRIs v2 | 2fa14a81-718b-4b78-910b-97e5c3ae2271 | S1–S11 | Guardado, OFF |
| RO - Resumen cierre de sustentos de KRIs v2 | d0564e39-2bfa-4fca-b593-ed9eca36bbb5 | X1, X2, 4.2, 4.3 (X3 no aplicado: variable sin uso, inofensiva) | Importado vía paquete (Update), OFF |

- El Resumen v2 se actualizó importando `KRIs_v2_import/Resumen_KRIs_v2_import.zip` (paquete legacy, opción **Update**, conexiones SharePoint y Outlook de riesgooperacional). Flow checker: 0 errores.
- Al encender la Bitácora v2 escribirá en el Excel real `Bitacora_Sustentos_KRI.xlsx`.
- Para producción: cambiar los destinatarios de prueba (jlicla; lpalacios) por los reales y encender los v2 (no los originales).

## Modo prueba del Seguimiento mensual de KRIs v2 (23-dic-2026)

Permite ejecutar el Seguimiento cualquier día sin tocar las áreas reales.

| Cambio | Detalle |
|---|---|
| `var_modo_prueba` (nuevo) | Initialize variable, Boolean, **false** por defecto. Antes de `cond_es_primer_dia_habil`. |
| `cond_es_primer_dia_habil` | Or: `var_fecha_hoy = var_primer_dia_habil_mes` **o** `var_modo_prueba = true`. |
| `fil_kri_activos` | `ESTADO = if(var_modo_prueba,'PRUEBA','ACTIVO')` (resto igual: MENSUAL, correo, área, cod, evidencias). |
| `cmp_nombre_json_control_kri` | En modo prueba el JSON se llama `control_recordatorios_kri_AAAA_MM_mes_PRUEBA.json` (no pisa/borra el real). |
| `Maestro_KRIs.xlsx` | Fila 7: `COD_AREA 99`, `AREA PRUEBA`, correo jlicla, `FRECUENCIA Mensual`, `ESTADO PRUEBA`. Nunca entra en ejecución real (exige ACTIVO). |

**Uso:** en el diseñador poner `var_modo_prueba` = true → Save → Test/Run manual (el flujo debe estar On) → revisar → volver a **false** → Save. Trabaja solo en `Seguimiento KRIs/<año>/99. PRUEBA/<mes>/`.
**Importante:** no dejar `var_modo_prueba = true`: la ejecución real del primer día hábil solo procesaría la fila PRUEBA.

**Prueba ejecutada 23-dic-2026 12:56 — OK (13 s, todo en verde).** El filtro devolvió solo la fila 99 PRUEBA; las 5 áreas reales quedaron fuera. Se crearon `99. PRUEBA/12. Diciembre/Sustentos`, el link y el correo, y el JSON `control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` en Control Recordatorios. Después se volvió a `var_modo_prueba = false` y el flujo quedó apagado.

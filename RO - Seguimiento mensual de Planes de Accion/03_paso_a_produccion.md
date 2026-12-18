# Paso a producción – "RO - Seguimiento mensual de Planes de Acción"

Estado actual: **modo prueba**. Última ejecución exitosa: 16-dic-2026 08:00 (30 correos enviados solo a las cuentas de prueba).

En modo prueba el flujo:
- corre **todos los días menos** el primer día hábil (condición invertida);
- envía cada correo de seguimiento **solo a las cuentas de prueba** (analista y jefe de RO);
- muestra el destinatario real (TO) y los dueños (CC) **dentro del cuerpo**, en el bloque **"Validación entorno prueba"**.

> Antes de editar: **Guardar como** una copia del flujo (respaldo) y anotar aquí la fecha.

---

## Cambios obligatorios

Valores verificados en la definición del flujo (ejecución 16-dic-2026 08:00).

| # | Dónde (acción del flujo) | Campo | Valor actual (prueba) | Valor en producción | ✔ |
|---|---|---|---|---|---|
| 1 | `cond_es_primer_dia_habil_mes` | Condición | `igual(hoy, primer día hábil)` **= false** | `igual(hoy, **último** día hábil)` **= true** (fórmula y operando, ambos cambian) | ☐ |
| 2 | `send_email_seguimiento_planes` (dentro de `loop_responsables`) | **Para (To)** | 2 correos fijos de prueba (cuentas de RO) | `@{items('loop_responsables')?['correo']}` | ☐ |
| 3 | `send_email_seguimiento_planes` | **CC** (*Mostrar opciones avanzadas*; hoy **no existe** el campo) | — | `@{outputs('cmp_correos_duenos_cc_texto')}` (ya viene separado por `;`) | ☐ |
| 4 | `send_email_seguimiento_planes` | **Cuerpo (Body)** | contiene el bloque HTML entre `<!-- VALIDACIÓN ENTORNO PRUEBA -->` y `<!-- SALUDO -->` (un `<tr>…</tr>` que muestra "TO real – Responsable", "CC real – Dueño(s)" y "Dueño referencial") | **borrar desde `<!-- VALIDACIÓN ENTORNO PRUEBA -->` hasta justo antes de `<!-- SALUDO -->`** | ☐ |
| 5 | `send_email_seguimiento_planes` | Asunto | `Seguimiento de Planes de Acción – Cierre @{variables('var_mes_texto')} @{variables('var_anio')}` | **sin cambio** (no tiene marca de prueba) | ✔ |

Notas:
- El cuerpo HTML se edita más fácil en **Vista de código** (`</>`) del correo, o desde "Editar en vista de código" del campo Body.
- Las expresiones de los puntos 2 y 3 son las mismas que hoy se imprimen en el bloque de prueba, así que ya están probadas.
- `cmp_correos_duenos_cc_texto` = `@join(outputs('cmp_correos_duenos_cc_unicos'), ';')` → ya excluye repetidos y al propio responsable. Si un responsable no tiene dueños distintos de él, el CC queda vacío (el conector lo acepta).
- `var_control_recordatorios` ya guarda `to` y `cc` reales, así que el JSON de control no cambia.

## Guía paso a paso (para aplicar los cambios 1–4)

1. **Respaldo:** en la página del flujo → **Guardar como** → nombre `RO - Seguimiento mensual de Planes de Acción (respaldo AAAA-MM-DD)`. Dejar la copia **apagada**.
2. Abrir el flujo original → **Editar**.
3. **Condición (cambio 1):**
   1. Expandir `cond_es_primer_dia_habil_mes`.
   2. Abrir el editor de expresión del campo izquierdo de la condición (hoy calcula "primer día hábil") y **reemplazar todo** su contenido por la expresión de "último día hábil" (ver abajo).
   3. En la fila de la condición, el valor de la derecha dice `false` → cambiarlo a `true`.
   4. Verificar que las acciones (get tbl planes, etc.) sigan en la rama **True** y que la rama **False** siga con 0 acciones.

   **Expresión nueva (último día hábil del mes, reemplaza la expresión completa del lado izquierdo):**
   ```
   equals(
     formatDateTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),'yyyy-MM-dd'),
     if(
       equals(dayOfWeek(addDays(startOfMonth(addToTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),1,'Month')),-1)),6),
       formatDateTime(addDays(addDays(startOfMonth(addToTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),1,'Month')),-1),-1),'yyyy-MM-dd'),
       if(
         equals(dayOfWeek(addDays(startOfMonth(addToTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),1,'Month')),-1)),0),
         formatDateTime(addDays(addDays(startOfMonth(addToTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),1,'Month')),-1),-2),'yyyy-MM-dd'),
         formatDateTime(addDays(startOfMonth(addToTime(convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time'),1,'Month')),-1),'yyyy-MM-dd')
       )
     )
   )
   ```
   Lógica: calcula el último día calendario del mes (`addDays(startOfMonth(addToTime(hoy,1,'Month')),-1)`); si ese día es sábado (`6`) retrocede 1 día (viernes); si es domingo (`0`) retrocede 2 días (viernes); si no, lo deja igual. El mes de referencia que procesa el flujo (`var_fin_mes`) no se toca — solo cambia el día en que se dispara.
4. **Correo (cambios 2–4):** expandir `cond_existen_errores_validacion` → rama **False** → `loop_responsables` → abrir `send_email_seguimiento_planes`.
   1. **Para:** borrar los 2 correos fijos y pegar `@{items('loop_responsables')?['correo']}` (o insertarlo con el panel de expresiones: `items('loop_responsables')?['correo']`).
   2. **CC:** *Mostrar opciones avanzadas* → campo **CC** → pegar `@{outputs('cmp_correos_duenos_cc_texto')}` (expresión: `outputs('cmp_correos_duenos_cc_texto')`).
   3. **Cuerpo:** activar la vista de código del cuerpo (`</>`), buscar `<!-- VALIDACIÓN ENTORNO PRUEBA -->` y borrar desde esa línea **hasta justo antes** de `<!-- SALUDO -->`. No borrar el `<!-- SALUDO -->`.
5. **Guardar**. Si aparece error de validación, revisar comillas o etiquetas HTML sueltas del paso 4.3.
6. Revisar en **Comprobador de flujo** que no haya errores ni advertencias nuevas.
7. Llenar la tabla de registro (al final de este documento).

> Cuándo hacerlo: unos días **antes** del último día hábil del mes, para que el primer envío real sea el automático de las 08:00 de ese día. No ejecutar manualmente después de que salieron los correos reales en el mes.

---

## Cambios recomendados (no bloqueantes)

| # | Dónde | Cambio |
|---|---|---|
| 6 | `var_fecha_plazo` (se muestra en el correo) | Mostrar en formato `dd/MM/yyyy` en lugar de `yyyy-MM-ddT00:00:00Z`. |
| 7 | `send_email_alerta_validacion` | Hoy va a las 2 cuentas de RO (To fijo). Es una alerta interna, así que normalmente **se mantiene**; solo cambiar si otra persona debe recibirla. |
| 8 | Flujos relacionados que leen `control_recordatorios_<año>_<MM>_<mes>.json` ("RO - Recordatorios de sustentos…", "RO - Resumen cierre de sustentos…") | Revisar si también tienen destinatarios de prueba; pasarlos a producción **al mismo tiempo**. |
| 9 | Ver sección 7 de `02_documentacion_flujo.md` | Borrado/recreación del Excel por unidad si el flujo corre dos veces en el mes, unidades duplicadas, etc. |

---

## Riesgo al activar

Con el punto 1 aplicado (fórmula de último día hábil + `true`), el flujo **solo hará el envío el último día hábil del mes**.
- Si se activa a mitad de mes, **no enviará nada hasta el siguiente último día hábil**.
- Si se necesita un envío inmediato, ejecutarlo una vez manualmente **antes** de cambiar la condición, ya con los puntos 2–5 aplicados.
- Una vez que los responsables reciben el correo, no se debe volver a correr el flujo en el mismo mes: el Excel de cada unidad se borra y se recrea.

## Verificación después del cambio

1. Ejecutar una prueba controlada (o esperar el último día hábil) y revisar en el historial:
   - `cond_es_primer_dia_habil_mes` → rama correcta.
   - En `loop_responsables`, entradas del envío: **To** = responsable, **CC** = dueños, sin bloque de prueba en el cuerpo.
2. Confirmar con 1–2 responsables que recibieron el correo y que los enlaces (Excel y carpeta de sustentos) abren.
3. Registrar fecha de paso a producción en `00_detalles_flujo.md` y en el índice del `README.md`.

| Fecha | Quién | Cambios aplicados | Resultado |
|---|---|---|---|
| | | | |

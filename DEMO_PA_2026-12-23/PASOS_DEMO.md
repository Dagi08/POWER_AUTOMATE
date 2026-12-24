# Demo flujos de Planes de Acción – 24-dic-2026

Todas las rutas son del sitio SharePoint **Riesgos No Financieros** → **Documentos**.
Ruta base: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos Compartidos/`

Todos los correos de la demo llegan a **jlicla@mafperu.com y lpalacios@mafperu.com** (destinatarios de prueba).

## Contenido de esta carpeta

| Archivo | Dónde se sube | Para qué |
|---|---|---|
| `1_Control_Recordatorios/control_recordatorios_DEMO_recordatorio1.json` | `Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios` | Dispara el **Recordatorio 1** |
| `1_Control_Recordatorios/control_recordatorios_DEMO_recordatorio2.json` | `Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios` | Dispara el **Último recordatorio** y se mueve solo a `Historico` |
| `2_Historico/control_recordatorios_2026_11_noviembre.json` | `Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios/Historico` | Dispara el **Resumen de cierre** (corte = 2026-12-24) |
| `3_Sustentos/Sustento_DEMO_PA-0025.txt` | `Riesgo Operacional/Seguimiento de planes de acción/N03. Otorgamiento Crediticio/Productos y Marketing/Seguros/Sustentos PA/PA-0025` | Dispara la **Bitácora** |
| `3_Sustentos/Sustento_DEMO_PA-0037.txt` | `.../Seguros/Sustentos PA/PA-0037` | Segundo sustento (opcional) |

Los JSON de recordatorios tienen un solo responsable (Bambarén, planes PA-0025 y PA-0037), así que cada recordatorio genera **1 correo**. El JSON de resumen tiene los 30 responsables y 126 planes reales.

> No subir nada encima del JSON real `control_recordatorios_2026_11_noviembre.json` que está en `Control Recordatorios`. Ese es el de producción.

## Rutas exactas de subida

Copiar el enlace en el navegador abre directamente la carpeta en SharePoint.

### A. Sustentos (alerta de Bitácora)

| Archivo | Carpeta destino |
|---|---|
| `3_Sustentos/Sustento_DEMO_PA-0025.txt` | `Documentos > Riesgo Operacional > Seguimiento de planes de acción > N03. Otorgamiento Crediticio > Productos y Marketing > Seguros > Sustentos PA > PA-0025` |
| `3_Sustentos/Sustento_DEMO_PA-0037.txt` | `Documentos > Riesgo Operacional > Seguimiento de planes de acción > N03. Otorgamiento Crediticio > Productos y Marketing > Seguros > Sustentos PA > PA-0037` |

Enlaces:
- PA-0025: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Seguimiento%20de%20planes%20de%20acci%C3%B3n/N03.%20Otorgamiento%20Crediticio/Productos%20y%20Marketing/Seguros/Sustentos%20PA/PA-0025`
- PA-0037: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Seguimiento%20de%20planes%20de%20acci%C3%B3n/N03.%20Otorgamiento%20Crediticio/Productos%20y%20Marketing/Seguros/Sustentos%20PA/PA-0037`

Regla del flujo: solo registra archivos que estén dentro de `.../<Macroproceso>/<Área>/<Unidad>/Sustentos PA/<PA-XXXX>/`. Toma el código del plan de la carpeta `PA-XXXX` y macroproceso/área/unidad de las 3 carpetas anteriores. **No valida** que esas carpetas correspondan al plan; para la demo usar exactamente las rutas de arriba. Se puede usar cualquier archivo (PDF, Word, Excel, txt); evitar nombres que empiecen con `~$` o terminen en `.tmp`.

### B. JSON de alertas (Recordatorios)

| Archivo | Carpeta destino |
|---|---|
| `1_Control_Recordatorios/control_recordatorios_DEMO_recordatorio1.json` | `Documentos > Riesgo Operacional > Mapa de riesgos > Plantillas > Control Recordatorios` |
| `1_Control_Recordatorios/control_recordatorios_DEMO_recordatorio2.json` | `Documentos > Riesgo Operacional > Mapa de riesgos > Plantillas > Control Recordatorios` |

Enlace: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Mapa%20de%20riesgos/Plantillas/Control%20Recordatorios`

Subirlos **directamente** en `Control Recordatorios` (no dentro de `Historico`). El flujo lee todos los `.json` de esa carpeta, excepto los de `Historico`.

### C. JSON del Resumen de cierre

| Archivo | Carpeta destino |
|---|---|
| `2_Historico/control_recordatorios_2026_11_noviembre.json` | `Documentos > Riesgo Operacional > Mapa de riesgos > Plantillas > Control Recordatorios > Historico` |

Enlace: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Mapa%20de%20riesgos/Plantillas/Control%20Recordatorios/Historico`

El nombre **debe** ser exactamente `control_recordatorios_2026_11_noviembre.json` (en diciembre el Resumen busca el JSON de noviembre). Antes de subirlo, confirmar que en `Historico` no exista ya un archivo con ese nombre; si existe, SharePoint pide reemplazar o renombrar.

## Qué modificar en los JSON para que salgan las alertas

Los JSON están listos para el **24-dic-2026**. Si la demo se hace otro día, abrir cada JSON con el Bloc de notas (o VS Code), cambiar **solo** estos campos y guardar antes de subirlo. Las fechas van entre comillas con formato `AAAA-MM-DD` (se acepta también `AAAA-MM-DDT00:00:00Z`). Los `true`/`false` van sin comillas.

Llamamos **HOY** a la fecha de la demo (debe ser lunes a viernes) y **MAÑANA** a cualquier fecha posterior.

### control_recordatorios_DEMO_recordatorio1.json → "Recordatorio 1"

| Campo | Valor | Valor actual (24-dic) |
|---|---|---|
| `fecha_recordatorio_3` | HOY | `"2026-12-24T00:00:00Z"` |
| `fecha_recordatorio_5` | una fecha **posterior** a HOY | `"2026-12-31T00:00:00Z"` |
| `recordatorio_3_enviado` | `false` | `false` |
| `recordatorio_5_enviado` | `false` | `false` |
| `estado` | `"ACTIVO"` | `"ACTIVO"` |

Regla: sale si HOY ≥ `fecha_recordatorio_3` **y** HOY < `fecha_recordatorio_5`.

### control_recordatorios_DEMO_recordatorio2.json → "Último recordatorio"

| Campo | Valor | Valor actual (24-dic) |
|---|---|---|
| `fecha_recordatorio_3` | una fecha **anterior** a HOY | `"2026-12-22T00:00:00Z"` |
| `fecha_recordatorio_5` | HOY | `"2026-12-24T00:00:00Z"` |
| `recordatorio_3_enviado` | `true` (para que no mande también el recordatorio 1) | `true` |
| `recordatorio_5_enviado` | `false` | `false` |
| `estado` | `"ACTIVO"` | `"ACTIVO"` |

Regla: sale si HOY ≥ `fecha_recordatorio_5`. Después el flujo pone `estado: "CERRADO"` y mueve el archivo a `Historico`.

### control_recordatorios_2026_11_noviembre.json (carpeta 2_Historico) → "Resumen de cierre"

| Campo | Valor | Valor actual (24-dic) |
|---|---|---|
| `fecha_corte_resumen` | HOY | `"2026-12-24"` |
| `resumen_cierre_enviado` | `false` | `false` |

Regla: sale si HOY ≥ `fecha_corte_resumen` y `resumen_cierre_enviado = false`. **No cambiar el nombre del archivo.** Si la demo fuera en enero, el Resumen buscaría `control_recordatorios_2026_12_diciembre.json` (mes anterior) y habría que renombrarlo así.

### Para repetir una alerta

Cada envío deja el campo de "enviado" en `true` dentro del mismo archivo en SharePoint. Para volver a mostrarla: borrar el JSON de SharePoint y subir de nuevo el de esta carpeta (que sigue en `false`). El de recordatorio 2 queda en `Historico` después del envío: borrarlo de ahí antes de volver a subirlo a `Control Recordatorios`.

### Campos que NO se tocan

`periodo`, `mes`, `anio`, `destinatarios`, `links_generados`, `links_sustentos_pa`. Si se rompe una coma o una comilla, el flujo falla al leer el JSON: abrirlo con VS Code antes de subir (marca en rojo los errores). No pegarlo en validadores web: contiene nombres y correos reales.

## Antes de la demo (temprano)

- A las **08:00** el flujo Recordatorios corre solo con el JSON real y envía el **Recordatorio 1 real** (30 correos a jlicla/lpalacios). Sirve como evidencia de que el flujo funciona con datos reales.
- Revisar que estén así:
  - Seguimiento mensual PA: **no se toca** (ya generó el JSON correcto).
  - Recordatorios PA: **On**.
  - Resumen PA: Off (se enciende en el paso 3).
  - **RO - Bitacora automatica de sustentos de Planes de Accion v2**: Off (se enciende en el paso 1).

## Paso 1 – Bitácora de sustentos

1. Power Automate → Mis flujos → **RO - Bitacora automatica de sustentos de Planes de Accion v2** → **Turn on**.
2. Subir `Sustento_DEMO_PA-0025.txt` a la carpeta `Sustentos PA/PA-0025`.
3. Esperar **1 a 5 minutos** (el disparador revisa la carpeta cada pocos minutos). Conviene subirlo al inicio de la presentación.
4. Mostrar:
   - Historial de ejecuciones del flujo: **Succeeded**.
   - Nueva fila en `Riesgo Operacional/Mapa de riesgos/Plantillas/Bitacora_Sustentos_PA_PRUEBA.xlsx` (tabla `tblBitacoraSustentos`).
   - Correo "aviso sustento cargado".
5. (Opcional) subir `Sustento_DEMO_PA-0037.txt` a `PA-0037`. Si se suben varios a la vez, ahora se procesan uno por uno.

## Paso 2 – Recordatorios

1. Subir los 2 JSON de `1_Control_Recordatorios` a `Control Recordatorios`.
2. Power Automate → **RO - Recordatorios de sustentos de Planes de Acción** → **Run** (ejecución manual).
3. Mostrar:
   - Correo **"Recordatorio 1 - Planes de Acción pendientes de sustento"**.
   - Correo **"Último recordatorio - Planes de Acción pendientes de sustento"**.
   - En `Control Recordatorios`, `..._DEMO_recordatorio1.json` quedó con `recordatorio_3_enviado: true`.
   - `..._DEMO_recordatorio2.json` se movió a `Control Recordatorios/Historico` con `estado: CERRADO`.

Cómo decide el flujo (solo corre de lunes a viernes):
- Recordatorio 1: hoy ≥ `fecha_recordatorio_3`, hoy < `fecha_recordatorio_5`, `recordatorio_3_enviado = false`, `estado = ACTIVO`.
- Último recordatorio: hoy ≥ `fecha_recordatorio_5`, `recordatorio_5_enviado = false`, `estado = ACTIVO`. Después cierra el JSON y lo mueve a `Historico`.

## Paso 3 – Resumen de cierre

1. Subir `2_Historico/control_recordatorios_2026_11_noviembre.json` a `Control Recordatorios/Historico`.
2. Power Automate → **RO - Resumen cierre de sustentos de Planes de Acción** → **Turn on** → **Run**.
3. Esperar unos **6 minutos** (revisa las 126 carpetas de sustentos).
4. Mostrar el correo **"Resumen cierre de sustentos de Planes de Acción - noviembre 2026"**: PA-0025 (y PA-0037 si se subió) aparecen **Con Sustento** gracias al paso 1.
5. El JSON en `Historico` queda con `resumen_cierre_enviado: true`.
6. **Turn off** el flujo de Resumen.

Cómo decide el flujo: busca en `Historico` el archivo del **mes anterior** (`control_recordatorios_2026_11_noviembre.json`) y continúa si hoy ≥ los primeros 10 caracteres de `fecha_corte_resumen` (acepta `2026-12-24` y `2026-12-24T00:00:00Z`) y `resumen_cierre_enviado = false`.

## Después de la demo (limpieza, mismo día)

1. Apagar **Bitácora v2** (o dejarla encendida solo si se va a pasar a producción).
2. Borrar de `Control Recordatorios`: `control_recordatorios_DEMO_recordatorio1.json`. Si se queda, el 31-dic enviaría su "Último recordatorio".
3. Borrar de `Control Recordatorios/Historico`: `control_recordatorios_DEMO_recordatorio2.json` y **`control_recordatorios_2026_11_noviembre.json` (el de la demo)**. Si se queda, el 25-dic el JSON real llegaría con otro nombre y el resumen real leería el de la demo (que ya está marcado como enviado) y no saldría.
4. Borrar `Sustento_DEMO_PA-0025.txt` y `Sustento_DEMO_PA-0037.txt` de sus carpetas.
5. Verificar que Resumen PA quedó **Off**.

## Pasar Bitácora v2 a producción (después)

En el editor de Bitácora v2 cambiar:
1. `List rows present in a table` → `Mapa de riesgos/Mapa de Riesgos principal.xlsx`, tabla **Tabla2**.
2. `add row bitacora sustentos` → `/Riesgo Operacional/Mapa de riesgos/Plantillas/Bitacora_Sustentos_PA.xlsx`, tabla `tblBitacoraSustentos`.
3. `get metadata bitacora sustentos` → `/Documentos Compartidos/Riesgo Operacional/Mapa de riesgos/Plantillas/Bitacora_Sustentos_PA.xlsx`.
4. Guardar, cambiar destinatarios del correo a los definitivos y apagar/borrar el flujo de Bitácora original.

Nota: el Resumen lee la bitácora **real** (`Bitacora_Sustentos_PA.xlsx`), no la copia. Hoy eso no afecta el correo: "Con/Sin sustento" se calcula contando archivos en la carpeta del plan.

## Pendientes conocidos

- Seguimiento: el recordatorio +3 no salta fines de semana ni feriados (31-dic + 3 = domingo 3-ene). Corregir antes del cierre de diciembre.
- `Bitacora_Sustentos_PA.xlsx` real tiene 1 fila de prueba del 22-dic 12:04 (PA-0025) por quitar.
- Conexiones de los flujos están con la cuenta jlicla. riesgooperacional@mafperu.com es co-owner de Bitácora v2; falta que esa cuenta reemplace las conexiones.

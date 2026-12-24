# Demo flujos de KRIs – 24-dic-2026

Todas las rutas son del sitio SharePoint **Riesgos No Financieros** → **Documentos**.
Ruta base: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos Compartidos/`

Se usan **solo los flujos v2** (los originales no se pueden guardar: su creador ya no existe). Todos los correos llegan a **jlicla@mafperu.com y lpalacios@mafperu.com** (destinatarios de prueba).

| Flujo | Estado normal |
|---|---|
| RO - Seguimiento mensual de KRIs v2 | Off |
| RO - Recordatorios de sustentos de KRIs v2 | Off |
| RO - Bitácora automática de sustentos de KRIs v2 | Off |
| RO - Resumen cierre de sustentos de KRIs v2 | Off |

Ninguno toca las áreas reales en la demo: todo trabaja con el área ficticia **99. PRUEBA** (`Seguimiento KRIs/2026/99. PRUEBA/`) y con la fila `COD_AREA 99 / ESTADO PRUEBA` de `Maestro_KRIs.xlsx`.

## Cómo funciona el JSON (importante)

En producción **nadie crea JSON a mano**. Hay un solo JSON KRI por mes, `control_recordatorios_kri_AAAA_MM_mes.json`:
1. **Seguimiento** lo crea en `Control Recordatorios` (primer día hábil del mes).
2. **Recordatorios** lo lee: manda el Recordatorio 1 en `fecha_recordatorio_3` y el Último en `fecha_recordatorio_5`; después lo cierra y lo mueve a `Historico`.
3. **Resumen** lo lee en `Historico` y en `fecha_corte_resumen` manda el resumen.

Para la demo, el Seguimiento en modo prueba (paso 0) crea `control_recordatorios_kri_2026_11_noviembre_PRUEBA.json`. Sus fechas son futuras (28 y 30-dic), así que para ver los correos **hoy** se reemplaza ese mismo JSON por las versiones de esta carpeta. Son idénticas al que generó el flujo; solo cambian las fechas y los indicadores de "enviado".

## Contenido de esta carpeta

| Archivo | Dónde se sube | Para qué |
|---|---|---|
| `1_Recordatorio1/control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` | `Control Recordatorios` (**reemplazar** el existente) | Dispara el **Recordatorio 1** |
| `2_Ultimo_recordatorio/control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` | `Control Recordatorios` (**reemplazar**) | Dispara el **Último recordatorio**; el flujo lo mueve solo a `Historico` |
| `3_Resumen_Historico/control_recordatorios_kri_2026_11_noviembre.json` | `Control Recordatorios/Historico` | Dispara el **Resumen de cierre** (sin `_PRUEBA`: es el nombre que busca el Resumen) |
| `3_Sustentos/Sustento_DEMO_KRI.txt` | `Seguimiento KRIs/2026/99. PRUEBA/12. Diciembre/Sustentos` | Dispara la **Bitácora** y hace que el Resumen muestre "Con sustento" |

Todo es del área ficticia **99 PRUEBA** (correo jlicla). Cada envío genera 1 correo.

## Rutas exactas

- Control Recordatorios: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Mapa%20de%20riesgos/Plantillas/Control%20Recordatorios`
- Historico: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Mapa%20de%20riesgos/Plantillas/Control%20Recordatorios/Historico`
- Sustentos PRUEBA: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros/Documentos%20Compartidos/Riesgo%20Operacional/Seguimiento%20KRIs/2026/99.%20PRUEBA/12.%20Diciembre/Sustentos`

**Cómo reemplazar:** SharePoint no edita `.json` en el navegador (solo vista previa). Arrastrar el archivo de esta carpeta a `Control Recordatorios` → **Reemplazar**. El nombre tiene que ser idéntico.

No subir nada encima de JSON reales: los de demo llevan `_PRUEBA` o (el del Resumen) el nombre de noviembre que hoy **no existe** en `Historico`. Si SharePoint pide reemplazar al subir el de Resumen, cancelar y revisar.

## Qué cambiar si la demo es otro día

Abrir el JSON con Bloc de notas o VS Code y cambiar solo estos campos. Fechas `"AAAA-MM-DD"`; `true`/`false` sin comillas. **HOY** = día de la demo (lunes a viernes).

| Archivo | Campo | Valor | Actual |
|---|---|---|---|
| 1_Recordatorio1 | `fecha_recordatorio_3` | HOY | `"2026-12-24"` |
| | `fecha_recordatorio_5` | posterior a HOY | `"2026-12-31"` |
| | `recordatorio_3_enviado`, `recordatorio_5_enviado` | `false` | `false` |
| 2_Ultimo_recordatorio | `fecha_recordatorio_5` | HOY | `"2026-12-24"` |
| | `recordatorio_3_enviado` | `true` | `true` |
| | `recordatorio_5_enviado` | `false` | `false` |
| 3_Resumen_Historico | `fecha_corte_resumen` | HOY o anterior | `"2026-12-24"` |
| | `resumen_cierre_enviado` | `false` | `false` |

Reglas: Recordatorio 1 sale si HOY ≥ rec3 y HOY < rec5; Último sale si HOY ≥ rec5; Resumen sale si HOY ≥ corte. En todos, `estado` debe ser `"ACTIVO"` (salvo el de Resumen, que no lo revisa). No tocar `periodo`, `mes`, `anio`, `destinatarios`.

Si la demo fuera en enero, el Resumen buscaría `control_recordatorios_kri_2026_12_diciembre.json`.

## Paso 0 – Seguimiento mensual (modo prueba)

El Seguimiento solo corre el **primer día hábil del mes**. Para la demo tiene un **modo prueba**:

1. Editar **RO - Seguimiento mensual de KRIs v2** → acción `var modo prueba` → Value = **true** → **Save**.
2. **Turn on** → **Test → Manually → Run flow**.
3. Mostrar:
   - Correo "Seguimiento KRI" al área PRUEBA.
   - Carpeta creada `Seguimiento KRIs/2026/99. PRUEBA/12. Diciembre/Sustentos`.
   - JSON `control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` en `Control Recordatorios` (fechas de recordatorio calculadas).
4. Volver `var modo prueba` = **false** → **Save** → **Turn off**.

En modo prueba solo procesa filas del Maestro con `ESTADO = PRUEBA` y el JSON lleva `_PRUEBA` en el nombre, así que no borra ni pisa el JSON real. **Nunca dejar `true`**: la ejecución real solo procesaría la fila PRUEBA.

## Paso 1 – Bitácora

1. **RO - Bitácora automática de sustentos de KRIs v2** → **Turn on**.
2. Subir `3_Sustentos/Sustento_DEMO_KRI.txt` a Sustentos PRUEBA (`99. PRUEBA/12. Diciembre/Sustentos`).
3. Esperar 1 a 5 minutos → ejecución **Succeeded**, nueva fila en `Mapa de riesgos/Plantillas/Bitacora_Sustentos_KRI.xlsx` y correo de aviso.
4. **Turn off**.

## Paso 2 – Recordatorios

1. Reemplazar en `Control Recordatorios` el JSON `_PRUEBA` por `1_Recordatorio1/...`.
2. **RO - Recordatorios de sustentos de KRIs v2** → **Turn on** → **Run** → correo **Recordatorio 1**. El JSON queda con `recordatorio_3_enviado: true`.
3. Reemplazar de nuevo por `2_Ultimo_recordatorio/...` → **Run** → correo **Último recordatorio**. El JSON pasa a `Historico` con `estado: CERRADO`.
4. **Turn off**.

## Paso 3 – Resumen de cierre

1. Subir `3_Resumen_Historico/control_recordatorios_kri_2026_11_noviembre.json` a `Historico`.
2. **RO - Resumen cierre de sustentos de KRIs v2** → **Turn on** → **Run**.
3. Correo de resumen noviembre 2026: área PRUEBA **Con sustento** (por el archivo del paso 1).
4. El JSON queda con `resumen_cierre_enviado: true`. **Turn off**.

## Después de la demo (limpieza)

1. Verificar que los 4 flujos v2 quedaron **Off** y `var modo prueba` = **false**.
2. Borrar de `Control Recordatorios`: `control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` (si quedó) y `control_recordatorios_kri_2026_11_noviembre.txt` (sobrante de pruebas anteriores).
3. Borrar de `Historico`: `control_recordatorios_kri_2026_11_noviembre_PRUEBA.json` y **`control_recordatorios_kri_2026_11_noviembre.json`** (el de la demo). Si se queda, el resumen real leería el de la demo.
4. Borrar la carpeta `Seguimiento KRIs/2026/99. PRUEBA` (papelera).
5. Borrar las filas de área PRUEBA de `Bitacora_Sustentos_KRI.xlsx`.
6. `Maestro_KRIs.xlsx` fila 99 PRUEBA: se puede dejar para futuras pruebas (no afecta ejecuciones reales).

## Pasar a producción

1. Cambiar destinatarios de prueba (jlicla; lpalacios) por los reales en:
   - Seguimiento v2 → `send_email_seguimiento_KRI` (To).
   - Recordatorios v2 → `send_email_recordatorio_3_kri` y `send_email_recordatorio_5_kri` (To).
   - Bitácora v2 → `send_email_aviso_carga_sustento_kri` (To).
   - Resumen v2 → `send_email_resumen_cierre_kri` (To).
2. Encender los 4 v2. Los originales quedan apagados.
3. Horarios: Seguimiento 08:00 diario (solo actúa el primer día hábil), Recordatorios diario lunes a viernes, Resumen 17:00 diario (solo actúa cuando llega el corte).

## Pendientes conocidos

- "Días hábiles" = lunes a viernes; no considera feriados de Perú.
- Los originales de KRIs siguen apagados; se puede renombrarlos "OLD -" y quitar "v2" a los nuevos.

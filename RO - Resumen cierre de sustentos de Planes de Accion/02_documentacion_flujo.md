# Documentación técnica – "RO - Resumen cierre de sustentos de Planes de Acción"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

El día de corte (el mismo del último recordatorio) revisa la carpeta de sustentos de cada plan, cuenta archivos y envía al equipo de RO un resumen: vencidos y pendientes, con y sin sustento, porcentaje reportado y detalle por plan. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. Calcula el **mes anterior a hoy** y arma el nombre esperado: `control_recordatorios_<año>_<MM>_<mes>.json`.
2. Busca ese archivo en `Control Recordatorios/Historico`. Si no existe, termina sin avisar.
3. `cond_json_corresponde_cierre_hoy`: continúa si hoy = `fecha_corte_resumen` y `resumen_cierre_enviado = false`.
4. Junta los planes de todos los destinatarios en `var_planes_esperados`.
5. Por cada plan: ubica su carpeta con `links_sustentos_pa`, lista los archivos (sin temporales) y lo marca "Con Sustento" o "Sin Sustento".
6. Calcula totales y porcentajes, y arma la tabla HTML.
7. Envía "Resumen cierre de sustentos de Planes de Acción - <periodo>" y marca `resumen_cierre_enviado = true`.

## 3. Problemas y observaciones

1. **Crítico – no se cumple la condición de fecha:** mismo problema de formato que en Recordatorios (`yyyy-MM-dd` contra `yyyy-MM-ddT00:00:00Z`).
2. **Crítico – no encontrará el JSON con el nuevo calendario.** El seguimiento ahora corre el último día hábil. Ejemplo: el 31-dic-2026 genera `…_2026_11_noviembre.json`, pero el corte es el 7-ene-2027 y ese día el resumen busca `…_2026_12_diciembre.json`. Con el calendario anterior (primer día hábil) los nombres sí coincidían.
3. Depende de que Recordatorios haya movido el JSON a `Historico` ese mismo día a las 08:00.
4. La lectura de Planes de Acción no tiene paginación (256 filas por defecto): faltarían descripciones en el resumen.
5. "Con sustento" significa que hay al menos un archivo en la carpeta en ese momento; no valida contenido ni que sea del mes evaluado.
6. Destinatario fijo de prueba (cuenta dsuclle).
7. Hay cálculos que no llegan al correo: tabla de pendientes, tabla de detalle de archivos y cruce con la bitácora.

## 4. Antes de encenderlo en producción

- [ ] Alinear el formato de fechas.
- [ ] Buscar el JSON por contenido (`fecha_corte_resumen` = hoy) en vez de por nombre del mes, o corregir el mes calculado.
- [ ] Activar paginación en `get_tbl_planes_de_accion`.
- [ ] Definir destinatarios del resumen.

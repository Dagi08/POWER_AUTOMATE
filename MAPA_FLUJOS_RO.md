# Mapa de los flujos RO

*Revisado el 21-dic-2026 desde las definiciones en Power Automate. No se modificó ni ejecutó nada.*

Son 8 flujos en dos procesos paralelos de 4 flujos. **Los 8 están apagados**, incluido el seguimiento mensual de Planes de Acción.

## Cómo se conectan

| Paso | Función | Planes de Acción | KRIs |
|---|---|---|---|
| 1 | Seguimiento mensual: crea carpetas, envía la solicitud y genera el JSON de control | 08:00, último día hábil | 08:00, primer día hábil (hoy corre a diario por condición de prueba) |
| 2 | Bitácora: registra cada archivo subido y avisa a RO | cada 5 min | cada 1 min |
| 3 | Recordatorios: lee el JSON, envía el +3 y el +7, cierra el JSON y lo mueve a `Historico` | 08:00 | 08:00 |
| 4 | Resumen de cierre: lee el JSON de `Historico` y reporta quién cargó | 17:00 | 08:00 (incompleto) |

Los pasos 1, 3 y 4 se comunican **solo por el JSON de control**: si 1 lo escribe mal, 3 no envía; si 3 no lo mueve, 4 no lo encuentra. La bitácora es independiente.

| | Planes de Acción | KRIs |
|---|---|---|
| Archivo base | `Mapa de Riesgos principal.xlsx` | `Maestro_KRIs.xlsx` |
| JSON de control | `control_recordatorios_<año>_<MM>_<mes>.json` | `control_recordatorios_kri_<año>_<MM>_<mes>.json` |
| Carpeta de sustentos | `Seguimiento de planes de acción/<Macroproceso>/<Área>/<Unidad>/Sustentos PA/<Cod. Plan>` | `Seguimiento KRIs/<año>/<Área>/<Mes>/Sustentos` |
| Bitácora | `Bitacora_Sustentos_PA.xlsx` | `Bitacora_Sustentos_KRI.xlsx` |

## Problema principal: las fechas no coinciden

| Proceso | Cómo se guarda en el JSON | Con qué se compara | Resultado |
|---|---|---|---|
| Planes de Acción | `2027-01-07T00:00:00Z` | `2027-01-07` | nunca coincide |
| KRIs | `07/01/2027` | `2027-01-07` | nunca coincide |

Los recordatorios y resúmenes corren, terminan "Succeeded" y no envían nada. **Corrección:** guardar `fecha_recordatorio_3`, `fecha_recordatorio_5` y `fecha_corte_resumen` como `yyyy-MM-dd` en los dos flujos de seguimiento mensual. `fecha_plazo` es solo texto para el correo: `dd/MM/yyyy`.

## Orden de corrección sugerido

1. **Seguimiento de Planes de Acción:** decidir si se enciende antes del 31-dic-2026 (último día hábil). Apagado, no enviará nada.
2. **Recordatorios de Planes de Acción:** excluir los JSON de KRIs. Hacerlo **antes** de corregir fechas.
3. **Ambos seguimientos:** corregir el formato de fechas.
4. **Planes de Acción:** mover el recordatorio +3 cuando cae en fin de semana, y corregir el mes que busca el resumen de cierre.
5. **Seguimiento de KRIs:** quitar `true = true`, no reemplazar el formato ya llenado, descruzar enlaces GPS / Seguros.
6. **Resumen de cierre de KRIs:** completar el flujo y pasarlo a las 17:00.
7. Paginación en las lecturas de Planes de Acción (bitácora y resumen).
8. Al final, reemplazar los destinatarios de prueba.

## Cambios en el seguimiento de Planes de Acción (18-dic-2026 14:16)

La definición actual ya tiene aplicado lo descrito en su `03_paso_a_produccion.md`:

- condición por **último día hábil** con valor `true`;
- Para = responsable real, CC = dueños de proceso;
- sin el bloque "Validación entorno prueba";
- alerta de validación solo a la cuenta lpalacios (antes, dos cuentas).

Quedó **apagado**. Sus últimas ejecuciones (16, 17 y 18-dic, 08:00) fueron exitosas, pero son anteriores a estos cambios: la versión de producción **no se ha ejecutado**.

## Alcance de la revisión

- Los otros 7 flujos no tienen ejecuciones en los últimos 28 días; los problemas se deducen de la definición, no de una ejecución.
- No se abrieron `Maestro_KRIs.xlsx`, las bitácoras ni los JSON de SharePoint.

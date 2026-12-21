# Documentación técnica – "RO - Recordatorios de sustentos de Planes de Acción"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Lee el JSON de control que deja el flujo de seguimiento mensual y envía a cada responsable dos recordatorios de carga de sustentos: el primero (+3 días) y el último, el día que vence el plazo (+7 días). Al enviar el último, cierra el JSON y lo pasa a `Historico`, donde lo busca el flujo de resumen de cierre. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. `cond_es_dia_habil`: solo continúa de lunes a viernes (no considera feriados).
2. `get_archivos_control_recordatorios` y `fil_json_control_activos`: toma los `.json` de `/Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios`, sin contar `Historico`.
3. `cond_enviar_recordatorio_3`: si hoy es `fecha_recordatorio_3`, no se envió antes y el estado es ACTIVO, envía "Recordatorio 1" por cada destinatario y marca `recordatorio_3_enviado = true`.
4. `cond_enviar_recordatorio_5`: misma lógica con `fecha_recordatorio_5`. Envía "Último recordatorio", marca `recordatorio_5_enviado = true` y `estado = CERRADO`.
5. `Move_file`: mueve el JSON a `Control Recordatorios/Historico`.

## 3. Problemas y observaciones

1. **Crítico – los recordatorios nunca se envían.** Compara hoy en formato `yyyy-MM-dd` con fechas que el seguimiento mensual guarda como `yyyy-MM-ddT00:00:00Z`. Los textos nunca son iguales. En consecuencia el JSON tampoco llega a `Historico` y el resumen de cierre no lo encuentra.
2. **Crítico al corregir el punto anterior – toma también los JSON de KRIs.** Ambos procesos usan la misma carpeta y este filtro no excluye `control_recordatorios_kri_`. Con las fechas alineadas, los responsables de KRI recibirían correos de Planes de Acción y este flujo cerraría o movería su JSON.
3. **Recordatorio en fin de semana:** el +3 cae sábado o domingo si el envío inicial es miércoles o jueves; como el flujo no corre esos días, se pierde. Pasaría en el próximo envío: jueves 31-dic-2026 + 3 = domingo 3-ene-2027.
4. Destinatario fijo de prueba (cuenta lpalacios) en los dos correos, y no existe CC.
5. `Move_file` usa conflicto = 2 (copiar con otro nombre). Si el archivo ya existe en `Historico`, quedaría renombrado y el resumen leería el antiguo. El flujo de KRIs usa 1 (reemplazar).

## 4. Antes de encenderlo en producción

- [ ] Alinear el formato de fechas con el seguimiento mensual (ver `MAPA_FLUJOS_RO.md`).
- [ ] Agregar a `fil_json_control_activos`: `not(startsWith(toLower(item()?['{FilenameWithExtension}']),'control_recordatorios_kri_'))`.
- [ ] Para: `items('loop_destinatarios_recordatorio_3')?['to']` y `items('loop_destinatarios_recordatorio_5')?['to']`; CC: el campo `cc` del mismo elemento.
- [ ] Cambiar el conflicto de `Move_file` a reemplazar.

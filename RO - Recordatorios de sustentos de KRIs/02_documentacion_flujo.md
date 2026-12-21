# Documentación técnica – "RO - Recordatorios de sustentos de KRIs"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Equivalente de KRIs a los recordatorios de Planes de Acción: lee el JSON de control de KRIs, envía el primer y el último recordatorio, y al final lo cierra y lo mueve a `Historico`. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. `cond_es_dia_habil`: solo lunes a viernes.
2. Toma de `/Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios` únicamente los archivos `control_recordatorios_kri_*.json`.
3. Continúa si `estado = ACTIVO`.
4. Si hoy = `fecha_recordatorio_3`: envía "Recordatorio 1 - Carga de sustentos KRI" y marca `recordatorio_3_enviado`.
5. Si hoy = `fecha_recordatorio_5`: envía "Último recordatorio", marca `recordatorio_5_enviado`, pone `estado = CERRADO` y mueve el JSON a `Historico` (reemplaza si existe).

## 3. Problemas y observaciones

1. **Crítico – los recordatorios nunca se envían:** compara `yyyy-MM-dd` con fechas guardadas como `dd/MM/yyyy`. Se corrige en el seguimiento mensual de KRIs.
2. Destinatario fijo de prueba (cuenta dsuclle), sin CC.
3. No considera feriados: si la fecha cae en feriado, igual se envía.

## 4. Antes de encenderlo en producción

- [ ] Corregir las fechas en el flujo de seguimiento mensual de KRIs.
- [ ] Para: campo `to` del destinatario en ambos correos; CC: campo `cc`.

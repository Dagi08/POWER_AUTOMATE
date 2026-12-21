# Documentación técnica – "RO - Resumen cierre de sustentos de KRIs"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Debería enviar, el día de corte, un resumen de áreas con y sin sustento de KRI. **Está incompleto:** solo cuenta archivos del área Seguros y no envía ningún correo. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. Calcula el mes anterior y busca `control_recordatorios_kri_<año>_<MM>_<mes>.json` en `Historico`.
2. Continúa si hoy = `fecha_corte_resumen` y `resumen_cierre_enviado = false`.
3. Por cada destinatario del área Seguros: cuenta los archivos de las carpetas `Seguros` y `GPS`, suma totales y arma filas HTML.
4. Fin. No hay más acciones.

## 3. Problemas y observaciones

1. **Crítico – flujo sin terminar:** no tiene acción de correo (tampoco conexión de Outlook), no marca `resumen_cierre_enviado` y no procesa las áreas distintas de Seguros.
2. **Crítico – formato de fechas:** compara `yyyy-MM-dd` con `dd/MM/yyyy`.
3. **Horario:** corre a las 08:00, igual que Recordatorios de KRIs, que ese mismo día mueve el JSON a `Historico`. Puede no encontrarlo, y además cortaría antes de que acabe el último día de plazo. El de Planes de Acción corre a las 17:00.
4. `var_html_archivos_cargados_kri` está declarada como entero y por su nombre debería ser texto; no se usa.

## 4. Antes de encenderlo en producción

- [ ] Completar la rama de las demás áreas (carpeta `ruta_sustentos`).
- [ ] Agregar el correo de resumen y la actualización de `resumen_cierre_enviado` (tomar como modelo el de Planes de Acción).
- [ ] Mover el horario a las 17:00.
- [ ] Alinear fechas en el seguimiento mensual de KRIs.

# Documentación técnica – "RO - Seguimiento mensual de KRIs"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Es el inicio del proceso de KRIs. Lee el maestro de KRIs, crea la carpeta del mes por área, copia el formato del mes anterior, envía a cada responsable la solicitud de sustentos y guarda el JSON de control para los recordatorios. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. Calcula fechas: primer día hábil, periodo (**mes anterior**), recordatorio 3, recordatorio 5, corte y plazo.
2. `cond_es_primer_dia_habil`: hoy = primer día hábil **o** `true = true`.
3. Lee `/Riesgo Operacional/Mapa de riesgos/Maestro_KRIs.xlsx` y filtra ESTADO = ACTIVO, FRECUENCIA = MENSUAL, con correo, área, código y evidencias.
4. Por cada fila crea `/Riesgo Operacional/Seguimiento KRIs/<año>/<cod>. <área>/<mes>. <Mes>/Sustentos`.
5. Copia desde la carpeta del mes anterior los archivos cuyo nombre contiene `KRI` y `FORMATO`, **reemplazando** si existen.
6. Si el área es Seguros (código 1), crea las subcarpetas `GPS` y `Seguros` con un enlace para cada una.
7. Crea enlaces de edición para toda la organización y envía "Seguimiento KRI <área> - <mes> <año>".
8. Borra y recrea `control_recordatorios_kri_<año>_<MM>_<mes>.json` en `Control Recordatorios`.

## 3. Problemas y observaciones

1. **Crítico – corre todos los días.** La condición `true = true` (dejada para pruebas) anula la validación del primer día hábil. Al encenderlo enviaría correos a diario.
2. **Crítico – riesgo de perder información.** Cada corrida vuelve a copiar el formato del mes anterior encima del actual; si el área ya lo llenó, se pierde lo escrito.
3. **Crítico – formato de fechas:** guarda recordatorios y corte como `dd/MM/yyyy`, pero Recordatorios y Resumen de KRIs comparan con `yyyy-MM-dd`. Nunca coinciden.
4. **Enlaces cruzados GPS / Seguros:** `cmp_url_sustentos_gps_kri` toma el enlace de Seguros y `cmp_url_sustentos_seguros_kri` el de GPS. En el correo inicial cada enlace abre la carpeta equivocada. El JSON (y por tanto los recordatorios) los tiene bien.
5. El periodo del correo es el mes anterior, pero la carpeta es la del mes actual (en diciembre: periodo "noviembre", carpeta "12. Diciembre"). La bitácora toma el mes de la carpeta. **Confirmar con RO** si es intencional.
6. Envía un correo por fila del maestro: un área con varios KRIs activos recibiría varios correos.
7. Destinatarios fijos de prueba (cuentas dsuclle y lpalacios), sin CC.

## 4. Antes de encenderlo en producción

- [ ] Quitar la fila `true = true` de `cond_es_primer_dia_habil`.
- [ ] Guardar `fecha_recordatorio_3`, `fecha_recordatorio_5` y `fecha_corte_resumen` en `yyyy-MM-dd`; dejar `fecha_plazo` en `dd/MM/yyyy`.
- [ ] Intercambiar los dos enlaces GPS / Seguros.
- [ ] Cambiar la copia del formato para que no reemplace archivos existentes.
- [ ] Para: `items('loop_kri_activos')?['CORREO_RESPONSABLE']`; CC: `outputs('cmp_cc_kri')`.

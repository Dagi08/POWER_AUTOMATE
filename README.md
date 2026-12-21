# Power Automate – Riesgo Operacional

Repositorio de documentación, revisión y diagnóstico de los flujos de **Power Automate** del área de Riesgo Operacional.

El objetivo es tener, para cada flujo, una carpeta con:
- qué hace y de qué archivos/conexiones depende,
- el historial de revisiones y errores encontrados,
- las correcciones aplicadas (en el flujo o en los archivos base).

> Este repositorio **no** contiene los flujos exportados ni los Excel de datos. Solo documentación en Markdown.

---

## Índice de flujos

> Para entender cómo se relacionan los 8 flujos y qué corregir primero: [`MAPA_FLUJOS_RO.md`](./MAPA_FLUJOS_RO.md).
> El detalle de cada acción y qué se puede modificar está en `04_acciones_una_por_una.md`, dentro de cada carpeta.

| # | Flujo | Carpeta | Frecuencia | Estado de la revisión | Última revisión |
|---|---|---|---|---|---|
| 1 | RO - Seguimiento mensual de Planes de Acción | [`RO - Seguimiento mensual de Planes de Accion/`](./RO%20-%20Seguimiento%20mensual%20de%20Planes%20de%20Accion/) | Diaria 08:00 (actúa el último día hábil del mes) | ✅ Corregido – ejecución exitosa 18-dic-2026 · cambios de producción aplicados ese día, sin ejecutar aún · **apagado** | 2026-12-21 |
| 2 | RO - Recordatorios de sustentos de Planes de Acción | [`RO - Recordatorios de sustentos de Planes de Accion/`](./RO%20-%20Recordatorios%20de%20sustentos%20de%20Planes%20de%20Accion/) | Diaria 08:00 | ⚠️ Con errores · apagado | 2026-12-21 |
| 3 | RO - Bitácora automática de sustentos de Planes de Acción | [`RO - Bitacora automatica de sustentos de Planes de Accion/`](./RO%20-%20Bitacora%20automatica%20de%20sustentos%20de%20Planes%20de%20Accion/) | Al subir archivo | ⚠️ Con errores · apagado | 2026-12-21 |
| 4 | RO - Resumen cierre de sustentos de Planes de Acción | [`RO - Resumen cierre de sustentos de Planes de Accion/`](./RO%20-%20Resumen%20cierre%20de%20sustentos%20de%20Planes%20de%20Accion/) | Diaria 17:00 | ⚠️ Con errores · apagado | 2026-12-21 |
| 5 | RO - Seguimiento mensual de KRIs | [`RO - Seguimiento mensual de KRIs/`](./RO%20-%20Seguimiento%20mensual%20de%20KRIs/) | Diaria 08:00 | ⚠️ Con errores · apagado | 2026-12-21 |
| 6 | RO - Recordatorios de sustentos de KRIs | [`RO - Recordatorios de sustentos de KRIs/`](./RO%20-%20Recordatorios%20de%20sustentos%20de%20KRIs/) | Diaria 08:00 | ⚠️ Con errores · apagado | 2026-12-21 |
| 7 | RO - Bitácora automática de sustentos de KRIs | [`RO - Bitacora automatica de sustentos de KRIs/`](./RO%20-%20Bitacora%20automatica%20de%20sustentos%20de%20KRIs/) | Al subir archivo | ⚠️ Con errores · apagado | 2026-12-21 |
| 8 | RO - Resumen cierre de sustentos de KRIs | [`RO - Resumen cierre de sustentos de KRIs/`](./RO%20-%20Resumen%20cierre%20de%20sustentos%20de%20KRIs/) | Diaria 08:00 | ⚠️ Con errores · apagado | 2026-12-21 |

Leyenda de estado: ⏳ Por revisar · 🔍 En revisión · ⚠️ Con errores · ✅ Corregido / OK

---

## Estructura del repositorio

```
POWER_AUTOMATE/
├── README.md                              ← este archivo (índice general)
├── .gitignore                             ← excluye *.xlsx y *.zip (datos y flujos exportados)
└── <Nombre del flujo>/                    ← una carpeta por flujo
    ├── 00_detalles_flujo.md               ← ficha: ID, entorno, disparador, conexiones, historial de ejecuciones
    ├── 01_diagnostico_ejecucion_AAAA-MM-DD.md  ← un archivo por cada revisión/diagnóstico
    ├── 02_documentacion_flujo.md          ← documentación técnica paso a paso
    └── 03_paso_a_produccion.md            ← checklist para pasar de modo prueba a producción
```

### Convenciones
- **Nombre de carpeta** = nombre del flujo en Power Automate, sin tildes ni caracteres especiales.
- **Archivos numerados** (`00_`, `01_`, `02_`…) para mantener el orden de lectura.
- Los diagnósticos llevan la **fecha** en el nombre; si hay varias revisiones el mismo día, se agregan secciones al mismo archivo.
- Las acciones del flujo se citan con su nombre interno entre comillas invertidas (por ejemplo `scp_validar_datos_criticos`).

---

## Cómo agregar un flujo nuevo

1. Crear la carpeta con el nombre del flujo.
2. Copiar la plantilla de `00_detalles_flujo.md` (ficha) y completarla desde la página de detalles del flujo.
3. Revisar la última ejecución y registrar hallazgos en `01_diagnostico_ejecucion_<fecha>.md`.
4. Documentar el flujo paso a paso en `02_documentacion_flujo.md`.
5. Agregar una fila en el **Índice de flujos** de este README.

### Plantilla de diagnóstico
```markdown
# Diagnóstico – <Flujo> – <fecha>

## Ejecución revisada
- Fecha/hora, ID de ejecución, estado (Succeeded / Failed / Canceled), duración

## Síntoma
- Qué alerta o error se observó

## Causa raíz
- Acción del flujo donde se origina y dato que lo provoca

## Solución
- Cambio propuesto/aplicado (flujo o archivo base) y quién lo aplicó

## Verificación
- Ejecución posterior y resultado
```

---

## Reglas de trabajo en las revisiones

- **Primero diagnosticar, luego modificar.** No se cambia el flujo ni los archivos base sin aprobación explícita.
- Registrar **todo cambio aplicado** (qué, dónde, cuántas celdas/acciones) en el diagnóstico correspondiente.
- En Excel Online, usar *Buscar y seleccionar* (Buscar / Reemplazar) y el *Cuadro de nombres*; no escribir con el foco en la cuadrícula.
- No subir al repositorio: archivos `.xlsx`, credenciales ni correos/datos personales completos.

---

## Lecciones aprendidas (aplican a varios flujos)

| Tema | Lección |
|---|---|
| Cruces por nombre | El flujo busca correos comparando el **texto exacto** del nombre (sin importar mayúsculas). Orden, tildes y segundos nombres deben coincidir con el **Diccionario**. Formato estándar: **Apellidos Nombres**. |
| Listas desplegables | La lista de "Dueño del Proceso" en *Mapa de Riesgos* sale de la hoja **Tablas** (columna *DueñodeProceso*). Un dueño nuevo se agrega primero en *Diccionario* (con correo) y luego en *Tablas*, con el mismo texto. |
| Valores "vacíos" | `coalesce()` no reemplaza cadenas vacías `""`, solo `null`; y un `"0"` no se considera vacío en las validaciones. |
| Validaciones que cancelan | Si una validación crítica falla, el flujo envía una alerta y termina con **Terminate** → la ejecución aparece como *Canceled*, no como *Failed*. |
| Lecturas lentas de Excel | La lectura de tablas grandes de Excel Online puede tardar >10 min y reintentar; es un riesgo de timeout. |

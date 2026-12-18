# Documentación técnica – "RO - Seguimiento mensual de Planes de Acción"

*Revisado el 16-dic-2026 desde Power Automate (Compartidos conmigo), leyendo la definición del flujo y la ejecución exitosa del 16-dic 08:00. No se modificó nada.*

## 1. Ficha del flujo

| Dato | Valor |
|---|---|
| Flow ID | 92b7c4d9-381a-4e5b-b58f-d5f9d4b7d586 |
| Entorno | Mitsui Auto Finance Perú S.A. (default) |
| Estado | On |
| Tipo / disparador | Recurrence: diario a las 08:00 (SA Pacific = hora Lima) |
| Creado / modificado | 07-abr-2026 / 15-dic-2026 10:17 |
| Propietario de las conexiones | lpalacios@mafperu.com (24 de 25 conexiones); riesgooperacional@mafperu.com (1, la que ejecuta el Office Script) |
| Copropietarios | 4 (se ven como co-owners en el detalle) |
| Duración última ejecución | 52 min 49 s (16-dic) |

## 2. Archivos y ubicaciones de SharePoint que usa

Sitio: `https://mafperu.sharepoint.com/sites/RiesgosNoFinancieros` – biblioteca **Documentos Compartidos**.

| Uso | Ruta | Acceso |
|---|---|---|
| Base de datos (lectura) | `/Riesgo Operacional/Mapa de riesgos/Mapa de Riesgos principal.xlsx` | Excel Online – 3 tablas |
| ├ Tabla planes | tabla `{…FFFF02000000}` (hoja Planes de Acción) | GetItems, paginación 5000 |
| ├ Tabla riesgos | tabla `{…FFFF00000000}` (hoja Mapa de Riesgos) | GetItems, paginación 5000 |
| └ Tabla directorio | tabla `{5920E860-…}` (Diccionario: NOMBRE, CORREO) | GetItems, paginación 5000 |
| Plantilla Excel | `/Riesgo Operacional/Mapa de riesgos/Plantillas/Seguimiento-Plantilla.xlsx` | se copia por cada unidad |
| Office Script | script id `01YEYY5WDRHJLJ5PT3PJH3GDTZGVZT3AVF` (OneDrive de riesgooperacional@) | llena el Excel de cada unidad |
| Salida por unidad | `/Riesgo Operacional/Seguimiento de planes de acción/<Macroproceso>/<Área>/<Unidad>/` | se crean carpetas |
| ├ Excel de la unidad | `Seguimiento Planes - <Unidad> - <mes> <año>.xlsx` | se borra y recrea en cada ejecución |
| └ Sustentos | `.../<Unidad>/Sustentos PA/<Cod. Plan>/` | una subcarpeta por plan |
| Control de recordatorios | `/Riesgo Operacional/Mapa de riesgos/Plantillas/Control Recordatorios/control_recordatorios_<año>_<MM>_<mes>.json` (+ carpeta `Historico`) | se borra y recrea |

**Permisos que crea:** enlaces de uso compartido tipo **edición** con alcance **toda la organización** para: el Excel de cada unidad, la carpeta "Sustentos PA" de cada unidad y la subcarpeta de cada plan. Cualquier persona de MAF que tenga el enlace puede editar.

## 3. Columnas del Excel que lee

- **Planes de Acción:** Estado del plan de acción, Fecha aprobada de implementación, Fecha compromiso de implementación, Nro. reprogramaciones, Cod. Plan, Proceso, Macroproceso, Área, Unidad, Origen, Detalle Origen, Código del Riesgo, Descripción del plan, Responsable.
- **Mapa de Riesgos:** Proceso, Dueño del Proceso.
- **Directorio:** NOMBRE, CORREO (el cruce se hace en minúsculas y sin espacios extremos; el nombre debe coincidir exacto, formato "Apellidos Nombres").

## 4. Flujo paso a paso

### 4.1 Inicialización (siempre se ejecuta)
Variables que calcula al inicio:

| Variable | Contenido |
|---|---|
| var_fin_mes | último día del mes anterior (fecha de corte) |
| var_mes_texto / var_anio | nombre del mes anterior en español y su año (ej. "noviembre 2026") |
| var_fecha_envio_inicial | hoy |
| var_fecha_recordatorio_3 | hoy + 3 días (vie +5, sáb +4, dom +3) |
| var_fecha_recordatorio_5 | hoy + 7 días (sáb +6, dom +5) |
| var_fecha_plazo | igual que recordatorio_5; es el plazo que se muestra en el correo |
| var_planes_all, var_planes_excel, var_links_excel_unidades, var_links_sustentos_pa, var_control_recordatorios | arreglos vacíos que se llenan después |
| var_html_vencidos / pendientes / links_excel | textos HTML para el correo |
| var_duenos_unicos, var_html_fechas | **no se usan** |

### 4.2 Condición "¿es primer día hábil del mes?" (`cond_es_primer_dia_habil_mes`)
Calcula el primer día hábil (si el 1 cae sábado → lunes 3; domingo → lunes 2).
**Ojo:** la condición está escrita como `igual(hoy, primer día hábil) = false`, o sea **todo el proceso corre cuando hoy NO es el primer día hábil**. Parece una inversión dejada para pruebas: hoy el flujo procesa y envía correos **todos los días** excepto el primer día hábil.

> **Decisión 2026-12-18:** al pasar a producción, el día objetivo cambia de "primer día hábil" a **"último día hábil del mes"** (no solo se corrige `false`→`true`, también se reescribe la fórmula de la fecha). El mes de referencia que procesa el flujo (`var_fin_mes` = fin del mes anterior) **no cambia**. Ver expresión nueva y pasos en `03_paso_a_produccion.md`.

### 4.3 Lectura y cruce de datos
1. `get_tbl_planes`, `get_tbl_riesgos`, `get_tbl_directorio`: leen las 3 tablas.
2. `fil_planes_activos`: deja planes con estado no vacío, distinto de **Implementado** y **Desestimado**, y con Fecha aprobada de implementación.
3. `sel_riesgos_map` (Proceso → Dueño) y `sel_directorio_map` (nombre normalizado → correo).
4. `loop_planes_accion` (por cada plan activo):
   - **Fecha de evaluación:** si Nro. reprogramaciones = 0 → Fecha aprobada; si > 0 → Fecha compromiso (convierte el número de serie de Excel a fecha).
   - **Estado:** sin fecha → SIN_FECHA; fecha ≤ fin del mes anterior → **VENCIDO**; si no → **PENDIENTE**.
   - Si es VENCIDO o PENDIENTE lo agrega a `var_planes_excel` con su estado de texto: Vencido / Vencido tras replanificación / Pendiente / Pendiente tras replanificación.
   - Responsable (o SIN_RESPONSABLE) → busca su correo en Directorio.
   - Dueño del proceso: busca el Proceso del plan en la tabla de riesgos → busca su correo en Directorio.
   - Agrega el plan a `var_planes_all` (correo, responsable, dueño, correo dueño, estado, fecha, plan, proceso, unidad, macroproceso, área).

### 4.4 Validación de datos críticos (`scp_validar_datos_criticos`)
Cuenta planes: sin correo de responsable, sin responsable, sin fecha, sin macroproceso/área/unidad, sin código de plan, sin correo de dueño.
- **Si hay al menos 1 error:** envía "ALERTA - Inconsistencias en seguimiento de planes de acción <mes> <año>" a lpalacios@ y jlicla@ con la tabla de conteos y **termina el flujo con estado Cancelado**. Por eso las ejecuciones con datos malos salen como "Canceled".
- **Si no hay errores:** continúa con 4.5.

### 4.5 Generación de Excel y carpetas por unidad (`loop_grupos_excel`)
Agrupa los planes por Macroproceso + Área + Unidad (únicos). Para cada grupo:
1. Limpia los nombres (quita / \ : * ? " < > |).
2. Crea (si no existen) las carpetas Macroproceso / Área / Unidad / Sustentos PA.
3. Por cada plan del grupo crea `Sustentos PA/<Cod. Plan>`, genera enlace de edición y lo guarda.
4. Lee la plantilla `Seguimiento-Plantilla.xlsx`; si ya existe el Excel del mes **lo borra** y lo crea de nuevo desde la plantilla.
5. **Espera 60 segundos** (para que SharePoint libere el archivo).
6. Ejecuta el Office Script con los planes del grupo en JSON para llenar el Excel.
7. Crea enlaces de edición del Excel y de la carpeta Sustentos PA y los guarda en `var_links_excel_unidades`.

### 4.6 Correo a cada responsable (`loop_responsables`)
Por cada correo de responsable único:
1. Filtra sus planes, separa Vencidos y Pendientes y arma la lista "N vencido(s) el dd/MM/yyyy" / "N pendiente(s) con fecha dd/MM/yyyy".
2. Junta los correos de los dueños de proceso (sin repetir y sin el propio responsable) como CC.
3. Arma la lista de enlaces: por cada unidad del responsable, "Excel de seguimiento | Carpeta de sustentos".
4. Envía **"Seguimiento de Planes de Acción – Cierre <mes> <año>"** (diseño HTML rojo MAF) con: resumen Vencidos/Pendientes, enlaces, reglas de replanificación (1ra: Vicepresidencia; 2da: VB Vicepresidencia + Comité de Riesgos) y plazo de atención.
   - **Modo prueba:** el correo va **solo a lpalacios@ y jlicla@**; el destinatario real (TO) y los dueños (CC) solo se muestran dentro del cuerpo en el bloque "Validación entorno prueba".
5. Registra al responsable en `var_control_recordatorios` (to, cc, planes, enlaces, recordatorio_3/5_enviado = false).

### 4.7 Archivo de control para recordatorios
Crea las carpetas `Control Recordatorios` e `Historico`, y guarda `control_recordatorios_<año>_<MM>_<mes>.json` con: periodo, fechas de envío / recordatorio 3 / recordatorio 5 / plazo, estado ACTIVO, banderas de recordatorios y resumen en false, destinatarios y todos los enlaces. Si ya existía el del mes, lo borra antes. Este archivo es el que probablemente leen los otros flujos "RO - Recordatorios de sustentos…" y "RO - Resumen cierre de sustentos…".

## 5. Conexiones

25 referencias de conexión, todas en estado **Connected**:
- SharePoint: 19 (lpalacios@)
- Excel Online (Business): 4 (3 de lectura con lpalacios@; 1 para el Office Script con **riesgooperacional@**)
- Office 365 Outlook: 2 (lpalacios@) → los correos salen desde el buzón de lpalacios@.

Hay una conexión distinta por casi cada acción; funciona, pero si una caduca hay que reparar varias.

## 6. Resultado de la última ejecución (16-dic-2026 08:00, Succeeded, 52 min 49 s)

| Métrica | Valor |
|---|---|
| Planes activos procesados | 120 |
| Grupos (unidades) con Excel generado | 31 |
| Subcarpetas de sustento por plan creadas | 126 |
| Responsables / correos enviados | 30 (a lpalacios@ y jlicla@, modo prueba) |
| Agrupaciones por fecha – vencidos / pendientes | 43 / 40 |
| Errores de validación | 0 (no se envió alerta) |
| Tiempo en loop de unidades | 48 min (≈31 × 60 s de espera + script) |
| Tiempo leyendo tabla planes | 33 s |

Historial reciente: 11-dic ejecuciones fallidas y canceladas; 12 al 15-dic canceladas por datos inconsistentes (dueños sin correo, ver `01_diagnostico_ejecucion_2026-12-15.md`); desde 15-dic 11:55 (prueba) y 15:09 / 16-dic 08:00 exitosas tras corregir el Excel.

## 7. Observaciones y posibles mejoras (para decidir antes de modificar)

1. **Condición de primer día hábil invertida** (`= false`): corre a diario y no el primer día hábil. Al pasar a producción se cambia el día objetivo a **último día hábil del mes** y se corrige a `= true` (ver `03_paso_a_produccion.md`).
2. **Destinatarios en modo prueba:** TO fijo a lpalacios@ y jlicla@; falta poner TO = responsable y CC = dueños. → Ver checklist y pasos exactos en `03_paso_a_produccion.md`.
3. **126 subcarpetas para 120 planes:** la agrupación usa `union` (distingue mayúsculas/espacios) pero el filtro por grupo no; si una unidad viene escrita de dos formas, sus planes se procesan dos veces y el Excel se sobrescribe. Conviene revisar.
4. **Enlaces por unidad:** se buscan solo por nombre de Unidad; si dos áreas tienen una unidad con el mismo nombre se toma el primer enlace.
5. **Plazo en formato técnico:** `var_fecha_plazo` es `yyyy-MM-ddT00:00:00Z` y así se muestra en el correo; mejor `dd/MM/yyyy`.
6. **Recordatorio 3 puede caer en fin de semana:** si se corre miércoles o jueves, +3 días cae sábado o domingo.
7. **Validación de dueño:** `coalesce` no reemplaza texto vacío, y un Proceso/Macroproceso "0" no cuenta como vacío.
8. **Espera de 60 s por unidad:** explica ~31 de los 53 minutos; se puede reducir o paralelizar con cuidado.
9. **Borrado y recreación del Excel de la unidad en cada ejecución:** si un responsable ya llenó su Excel y el flujo vuelve a correr en el mismo mes, pierde lo que escribió.
10. **Enlaces de edición para toda la organización:** valorar enlaces solo para personas específicas (responsable y dueño).
11. Variables sin uso: `var_duenos_unicos`, `var_html_fechas`.

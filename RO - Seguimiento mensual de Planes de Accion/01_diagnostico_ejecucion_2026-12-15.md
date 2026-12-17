# Diagnóstico ejecución 15-dic-2026 08:00 (Canceled)

Run ID: 08584042672749150244486770555CU30

## Qué pasó
1. `cond es primer dia habil mes` = True → entra a la rama principal.
2. `get tbl planes` tardó **10 min 14 s** (1 reintento; paginación mínima 5000 filas).
3. `loop planes accion` (120 planes) OK.
4. `scp validar datos criticos` → `fil error sin correo dueno` devolvió **1 plan**.
5. `cond existen errores validacion` = True → `send email alerta validacion` → **Terminate** (por eso el run sale "Canceled").

Correo enviado: "Planes sin correo de dueño del proceso: 1".

## Plan con el error
| Campo | Valor |
|---|---|
| Cod. Plan | **PA-0090** |
| ID / Código riesgo | 68 / RSK00068 |
| Macroproceso | **"0"** |
| Proceso | **"0"** |
| Área / Unidad | Productos Y Marketing / Productos |
| Responsable | Aramayo Gómez Maria Gracia (maramayo@) |
| Gerente | Muñiz Otero Valeria Paola |
| Estado | Pendiente tras replanif. — fecha 30-dic-2026 |

## Causa
El flujo obtiene el dueño así:
- `fil riesgo del proceso`: filtra `sel_riesgos_map` donde `proceso == Proceso del plan`
- `cmp dueno proceso`: `coalesce(first(...)?['dueno'], 'SIN_DUENO')`

En la hoja "Planes de Acción", PA-0090 tiene **Proceso = 0 y Macroproceso = 0**
(probablemente una fórmula/BUSCARV que devuelve 0 porque el riesgo RSK00068 no tiene
Proceso/Macroproceso cargado en su origen). Como no existe ningún proceso "0" en la tabla
de riesgos → dueño = SIN_DUENO → correo_dueno vacío → alerta y Terminate.

Nota: la validación "sin macroproceso, área o unidad" NO lo detectó porque "0" no es vacío.

## Solución (en el Excel, sin tocar el flujo)
Completar Proceso y Macroproceso del riesgo RSK00068 / plan PA-0090
(p. ej. proceso de Productos y Marketing que tenga dueño en la tabla de riesgos).

## Observaciones adicionales
- `get tbl planes` tarda ~10 min (reintento + paginación 5000) → riesgo de timeouts.
- Validación de macroproceso/proceso debería tratar "0" como vacío.

---
# Re-ejecución de prueba 15-dic-2026 10:08 (Test canceled)
Run ID: 08584042595875697027628198303CU00

- get tbl planes ahora tarda 8 s (antes 10 min).
- Misma alerta: "Planes sin correo de dueño del proceso: 1" → PA-0090.
- PA-0090 ya tiene Proceso = "N01.01. Planificación , Diseño e Implementación de Productos"
  y Macroproceso = "N01. Desarrollo y Gestión de Productos".
- Ahora dueno = "" (vacío), no "SIN_DUENO": el cruce SÍ encontró el proceso en la tabla de riesgos,
  pero esa fila tiene la columna **"Dueño del Proceso" vacía**.
  (sel_riesgos_map: proceso=item.Proceso, dueno=item['Dueño del Proceso']; en la tabla de riesgos
  hay 1 sola fila con N01.01 y su dueño está vacío).
- Nota: coalesce() no reemplaza "" por 'SIN_DUENO' (solo null), por eso sale vacío.

## Solución
En la hoja/tabla de riesgos ("Mapa de Riesgos"), completar **Dueño del Proceso** en el riesgo con
proceso N01.01 (RSK00068). El nombre debe existir en la tabla Directorio (Diccionario) para obtener su correo.

---

## Re-ejecución 11:25 (ID 08584042549523178664231642505CU06) — Canceled

- PA-0090 ya NO aparece en errores (resuelto).
- Nueva alerta: "Planes sin correo de dueño del proceso: 58".
- Causa: en "Dueño del Proceso" (Mapa de Riesgos) 4 dueños están escritos como "Nombre Apellidos", pero el Directorio los tiene como "apellidos nombres" → el cruce exacto falla y correo_dueno = "".

| Dueño en Mapa de Riesgos | Nombre en Directorio | Planes |
|---|---|---|
| Jose Luis Picoaga Romero | picoaga romero jose luis | 28 |
| Magaly Matos Conde | matos conde magaly | 17 |
| Arturo Tovar Silva | tovar silva arturo victor | 11 |
| Gonzalo Martín Labenita Pickling | labenita pickling gonzalo martin (sin tilde) | 2 |

- En la ejecución de 10:08 estos planes no fallaban → los valores cambiaron en el Excel entre 10:08 y 11:25.
- Solución: escribir los dueños exactamente como en Directorio (orden apellidos-nombres, segundo nombre, sin tilde en "martin").

### Comparación columna "Dueño del Proceso" (tbl riesgos, 248 filas) 10:08 vs 11:25
- 10:08: 50 vacíos; dueños incluían Castañeda Patricia (16), Robles Villanueva William Smith (28), Olivares Arbaiza Luis Fernando (14), Salazar Ramos Fiorella Margot (7).
- 11:25: 0 vacíos; esos 4 dueños ya no aparecen; nuevos en formato Nombre-Apellido: Jose Luis Picoaga Romero (42 filas), Magaly Matos Conde (20), Arturo Tovar Silva (14), Gonzalo Martín Labenita Pickling (5), Ana Milena Pinilla Velasquez (6, aún sin planes activos afectados).
- Arreglo recomendado: Buscar y reemplazar (Reemplazar todo) en hoja "Mapa de Riesgos", 5 reemplazos → formato del Directorio.
- Alternativa: agregar 5 filas alias en el Directorio con el mismo correo.

## Corrección aplicada en el Excel (2026-12-15, con autorización del usuario)
Formato estándar: "Apellidos Nombres" (igual que Diccionario). Reemplazar todo, dentro de Hoja, coincidir celda completa.

| Cambio | Diccionario | Tablas (lista desplegable) | Mapa de Riesgos |
|---|---|---|---|
| Jose Luis Picoaga Romero → Picoaga Romero Jose Luis | A27 (1) | 9 | 42 |
| Magaly Matos Conde → Matos Conde Magaly | ya OK | 7 | 20 |
| Arturo Tovar Silva → Tovar Silva Arturo Victor | ya OK | 2 | 14 |
| Gonzalo Martín Labenita Pickling → Labenita Pickling Gonzalo Martin | ya OK | 1 | 5 |
| Ana Milena Pinilla Velasquez → Pinilla Velasquez Ana Milena | ya OK | 1 | 6 |

- La lista desplegable de "Dueño del Proceso" (Mapa de Riesgos) es dependiente: =DESREF(CabProcesoNivel2A;COINCIDIR(G…)) → toma los dueños de la hoja Tablas, columnas H (ProcesoNivel2A) / I (DueñodeProceso). Por eso se corrigió también Tablas.
- Pendiente: re-ejecutar el flujo y validar.

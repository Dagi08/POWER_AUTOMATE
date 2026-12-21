# Documentación técnica – "RO - Bitácora automática de sustentos de Planes de Acción"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Cuando alguien sube un archivo a una carpeta `Sustentos PA/<Cod. Plan>`, agrega una fila en `Bitacora_Sustentos_PA.xlsx` con quién, cuándo, qué plan y el enlace, y avisa por correo al equipo de RO. No depende del JSON de control. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. Disparador: archivo nuevo en **toda** la biblioteca Documentos Compartidos (sin carpeta configurada).
2. `cond_es_sustento_pa`: continúa solo si la ruta contiene `sustentos pa` y `pa-`.
3. Obtiene de la ruta: código de plan, unidad, área y macroproceso; del archivo: usuario y correo de quien lo subió.
4. Lee la tabla Planes de Acción de `Mapa de Riesgos principal.xlsx` y busca la descripción del plan por código normalizado.
5. `crear_link_archivo_sustento`: crea enlace de **edición para toda la organización**.
6. `add_row_bitacora_sustentos`: agrega la fila en `/Riesgo Operacional/Mapa de riesgos/Plantillas/Bitacora_Sustentos_PA.xlsx` con estado "Registrado".
7. Crea un enlace a la bitácora y envía "Nuevo sustento cargado – <código>".

## 3. Problemas y observaciones

1. **Descripciones faltantes:** la lectura de Planes de Acción no tiene paginación y el conector devuelve 256 filas por defecto. La copia local del Excel tiene 347 planes, así que los que pasan de la fila 256 saldrían como "No encontrado en Mapa de Riesgos".
2. No excluye temporales (`~$`, `.tmp`), que podrían registrarse como sustento. La bitácora de KRIs sí excluye `.tmp`.
3. Se dispara con cualquier archivo de la biblioteca: consume ejecuciones innecesarias. Conviene limitarlo a `/Riesgo Operacional/Seguimiento de planes de acción`.
4. Destinatario fijo de prueba (cuenta dsuclle). Es un aviso interno: definir quién debe recibirlo.
5. Envía un correo por cada archivo; una carga de 20 archivos genera 20 correos.
6. Los enlaces de edición abiertos a toda la organización permiten alterar evidencias y la bitácora; bastaría lectura.

## 4. Antes de encenderlo en producción

- [ ] Activar paginación (5000) en `List_rows_present_in_a_table`.
- [ ] Excluir archivos temporales y limitar la carpeta del disparador.
- [ ] Definir el destinatario interno del aviso.

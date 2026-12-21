# Documentación técnica – "RO - Bitácora automática de sustentos de KRIs"

*Revisado el 21-dic-2026 leyendo la definición del flujo en Power Automate. No se modificó ni ejecutó nada.*

## 1. Qué hace

Cuando se sube un archivo a `Seguimiento KRIs/.../Sustentos`, agrega una fila en `Bitacora_Sustentos_KRI.xlsx` y avisa por correo al equipo de RO. No depende del JSON de control. Todas las rutas son del sitio `RiesgosNoFinancieros`.

## 2. Paso a paso

1. Disparador: archivo nuevo en `/Riesgo Operacional/Seguimiento KRIs`.
2. Continúa si la ruta contiene `sustentos` y el nombre no contiene `.tmp`.
3. Obtiene de la ruta: año, código de área, área, mes y tipo de sustento (Seguros, GPS o General).
4. Busca responsable y correo en `Maestro_KRIs.xlsx` por código de área.
5. Crea un enlace de edición al archivo (toda la organización).
6. Agrega la fila en `/Riesgo Operacional/Mapa de riesgos/Plantillas/Bitacora_Sustentos_KRI.xlsx` con estado "Registrado".
7. Envía "Carga de sustento KRI registrada - <área> / <tipo> - <mes> <año>".

## 3. Problemas y observaciones

1. El periodo registrado es el **mes de la carpeta**, que es un mes posterior al periodo pedido en el correo inicial. Confirmar con RO cuál corresponde.
2. Si un área tiene varios KRIs con distintos responsables, siempre registra el primero que encuentra.
3. No excluye temporales de Office (`~$`).
4. Destinatario fijo de prueba (cuenta dsuclle); envía un correo por archivo.
5. Enlaces de edición para toda la organización; para evidencias bastaría lectura.

## 4. Antes de encenderlo en producción

- [ ] Definir el destinatario interno.
- [ ] Excluir `~$`.
- [ ] Definir el criterio de periodo.

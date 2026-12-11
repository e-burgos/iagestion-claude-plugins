# Plugin de IA Gestión para Claude

Conecta Claude con tu cuenta de IA Gestión (líneas Óptica, Webs y Contable) por MCP remoto (https://app.iagestion.com.ar/api/mcp) y trae estas tareas:

- `ventas-del-dia`
- `buscar-cliente-o-ficha`
- `stock-bajo`
- `registrar-gasto-o-compra`
- `emitir-comprobante`
- `resumen-contable`
- `tienda-y-paginas`

Al usarlo, Claude te pide iniciar sesión en IA Gestión y autorizar el acceso; ahí elegís con qué comercio trabajar. Las fichas ópticas (recetas) solo aplican a ópticas y requieren el permiso opcional al autorizar. No se pega ninguna clave ni token.
Todo lo que Claude quiera escribir queda pendiente y se aprueba en «Conexiones de IA» del panel.
El módulo «Conexiones de IA (MCP)» lo prende soporte para tu comercio.

## Qué pueden hacer las herramientas del servidor

Además de leer los datos del comercio, el servidor MCP tiene herramientas que:

- **Crean y modifican registros:** clientes, fichas, productos, precios, presupuestos, compras, turnos y órdenes de servicio.
- **Envían mails:** un presupuesto al cliente, una invitación al equipo y avisos al cliente cuando se cancela o reprograma un turno.
- **Publican:** los cambios de la tienda online y sus páginas.
- **Borran:** clientes, productos, fichas, presupuestos, órdenes de servicio, categorías, páginas de la tienda y compras en borrador.
- **Mueven dinero:** registran ventas, cobros, devoluciones y movimientos de caja, y abren o cierran la caja.
- **Cambian accesos:** invitan o sacan personas del equipo y cambian sus roles y permisos.

Ninguna de esas acciones se aplica sola: cada una se confirma antes de aplicarse, borrar y las acciones sensibles piden una segunda confirmación, y todo queda en el historial de cambios del comercio.

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/iagestion-claude-plugins
/plugin install iagestion@centro-ia
```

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

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/iagestion-claude-plugins
/plugin install iagestion@centro-ia
```

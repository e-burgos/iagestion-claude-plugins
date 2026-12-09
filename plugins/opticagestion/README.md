# Plugin de Óptica Gestión para Claude

Conecta Claude con tu cuenta de Óptica Gestión por MCP remoto (https://app.opticagestion.com.ar/api/mcp) y trae estas tareas:

- `ventas-del-dia`
- `buscar-cliente-o-ficha`
- `stock-bajo`
- `registrar-gasto-o-compra`
- `emitir-comprobante`
- `resumen-contable`

Al usarlo, Claude te pide iniciar sesión en Óptica Gestión y autorizar el acceso. No se pega ninguna clave ni token.
Todo lo que Claude quiera escribir queda pendiente y se aprueba en «Conexiones de IA» del panel.
El módulo «Conexiones de IA (MCP)» lo prende soporte para tu comercio.

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/iagestion-claude-plugins
/plugin install opticagestion@centro-ia
```

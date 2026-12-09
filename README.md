# Plugin de IA Gestión para Claude

Marketplace con el plugin que conecta Claude con IA Gestión por MCP remoto. Es un solo plugin para las tres líneas: Óptica, Webs y Contable.

| Plugin      | Para                                                | Servidor MCP                           |
| ----------- | --------------------------------------------------- | -------------------------------------- |
| `iagestion` | Ópticas y comercios de IA Gestión (webs y contable) | `https://app.iagestion.com.ar/api/mcp` |

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/iagestion-claude-plugins
/plugin install iagestion@centro-ia
```

## Cómo funciona

- Al usarlo, Claude te pide iniciar sesión en tu cuenta y autorizar el acceso por OAuth; ahí elegís el comercio. No se pega ninguna clave ni token.
- Todo lo que Claude quiera escribir queda pendiente y se aprueba en «Conexiones de IA» del panel donde trabaja ese comercio. Emitir en ARCA y borrar piden un segundo paso en la web.
- Las fichas ópticas (recetas) solo aplican a ópticas y requieren el permiso opcional al autorizar.
- El módulo «Conexiones de IA (MCP)» lo prende soporte para tu comercio.

## Documentación y soporte

- IA Gestión: https://iagestion.com.ar/ia-asistida
- Soporte: soporte@iagestion.com.ar

Licencia MIT.

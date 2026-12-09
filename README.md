# Plugins de IA Gestión para Claude

Marketplace con los plugins que conectan Claude con las plataformas de IA Gestión por MCP remoto.

| Plugin          | Para                                        | Servidor MCP                                |
| --------------- | ------------------------------------------- | ------------------------------------------- |
| `opticagestion` | Ópticas que usan Óptica Gestión             | `https://app.opticagestion.com.ar/api/mcp`  |
| `iagestion`     | Comercios que usan IA Gestión (gestión, contabilidad y webs) | `https://app.iagestion.com.ar/api/mcp` |

## Instalación en Claude Code

```
/plugin marketplace add e-burgos/iagestion-claude-plugins
/plugin install opticagestion@centro-ia
```

Para IA Gestión, el segundo comando es `/plugin install iagestion@centro-ia`.

## Cómo funciona

- Al usarlo, Claude te pide iniciar sesión en tu cuenta y autorizar el acceso por OAuth. No se pega ninguna clave ni token.
- Todo lo que Claude quiera escribir queda pendiente y se aprueba en «Conexiones de IA» del panel. Emitir en ARCA y borrar piden un segundo paso en la web.
- El módulo «Conexiones de IA (MCP)» lo prende soporte para tu comercio.

## Documentación y soporte

- Óptica Gestión: https://app.opticagestion.com.ar/ia-asistida
- IA Gestión: https://iagestion.com.ar/ia-asistida
- Soporte: soporte@iagestion.com.ar

Licencia MIT.

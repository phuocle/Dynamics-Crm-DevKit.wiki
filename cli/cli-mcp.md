## Purpose

`devkit mcp` starts the DynamicsCrm.DevKit MCP server for AI agent integration. It can also print setup guidance or list available MCP tools.

## Syntax

```powershell
devkit mcp --auth FromPac --pacprofile default
devkit mcp devkit-codex --auth FromPac --pacprofile default
devkit mcp --tools
devkit mcp --setup-guide
```

## Options

| Option | Description |
|---|---|
| `[name]` | Optional MCP server instance name, for example `devkit-codex`. |
| `--transport` | MCP transport type. Default: `stdio`. |
| `--setup-guide` | Show MCP setup guide. |
| `--tools` | List available MCP tools. |
| `--category` | Tool category: `readonly` or `all`. Default: `all`. |
| `--dry-run` | Prevent mutating MCP operations from executing. |
| `--as-user` | Impersonate a user (systemuserid GUID or email) for the entire session. Requires System Administrator. |

## Related Pages

- [MCP-Tools](MCP-Tools)

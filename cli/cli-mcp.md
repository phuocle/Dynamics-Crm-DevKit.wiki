## Purpose

`devkit mcp` starts the DynamicsCrm.DevKit MCP server for AI agent
integration. It can also print setup guidance (`--setup-guide`) or list the
available MCP tools (`--tools`) without connecting.

## Syntax

```powershell
# connection from explicit arguments
devkit mcp --auth ClientSecret --url https://org.crm.dynamics.com --clientid APP_ID --clientsecret SECRET

# connection from the project .env (DEVKIT_* values)
devkit mcp devkit-codex

# helpers
devkit mcp --tools
devkit mcp --setup-guide
```

## Connection Priority

Explicit command-line arguments first, then `DEVKIT_*` values from the first
`.env` found by searching from the process working directory upward to the
drive root. OS environment variables are never read for connection values.
MCP clients should launch `devkit` with the project/workspace as its working
directory. Keep `.env` local and Git-ignored; the MCP config itself (without
secrets) can be committed.

## Options

| Option | Description |
|---|---|
| `[name]` | Optional MCP server instance name, for example `devkit-codex` (shown to MCP clients). |
| `--transport` | MCP transport type. Default: `stdio`. |
| `--category` | Tool category: `readonly` or `all`. Default: `all`. |
| `--dry-run` | Prevent mutating MCP operations from executing (read operations work normally). |
| `--as-user` | Impersonate a user (systemuserid GUID or email) for the entire session. Requires the connecting user to be a System Administrator — otherwise ignored with a warning. |
| `--setup-guide` | Show the full MCP setup guide (installation, `.env`, per-client configs). |
| `--tools` | List available MCP tools grouped by category (ReadOnly / Mutation). |

Connection options: `--auth` (`Interactive`, `DeviceCode`, `ClientSecret`,
`FromPac`, `OAuth`, `AD`), `--url`, `--clientid`, `--clientsecret`,
`--pacprofile`, `--username`, `--password`, `--domain`, or the legacy
`--conn` string.

## MCP Client Configuration Examples

Use a client-specific instance name so Task Manager and MCP diagnostics can
identify which AI client started the process:

```text
Claude      : devkit mcp devkit-claude        (.mcp.json)
Codex       : devkit mcp devkit-codex         (.codex/config.toml)
Copilot     : devkit mcp devkit-copilot       (.vscode/mcp.json)
Antigravity : devkit mcp devkit-antigravity   (.agents/mcp_config.json)
```

Tracked examples in the repo: `.mcp.json.example`, `.codex/config.toml.example`,
`.vscode/mcp.json.example`, `.agents/mcp_config.json.example` — copy one to
the real local config file. Run `devkit mcp --setup-guide` for the complete
guide with JSON snippets.

## Related Pages

- [MCP-Tools](MCP-Tools) — the DevKit MCP tools
- [Connection](Connection) — connection strings and auth types

## Purpose

`devkit mcp` starts the DynamicsCrm.DevKit MCP server for AI agent
integration. It can also print setup guidance (`--setup-guide`) or list the
available MCP tools (`--tools`) without connecting.

## Syntax

```powershell
# connection from explicit arguments (no .env required)
devkit mcp --auth ClientSecret --url https://org.crm.dynamics.com --clientid APP_ID --clientsecret SECRET

# connection from the project .env default group (DEVKIT_* values)
devkit mcp devkit-codex

# connection from a numbered project .env group (DEVKIT_1_*, DEVKIT_100_*, ...)
devkit mcp --env 1 devkit-codex-2 --dry-run
devkit mcp --env 100 devkit-uat --category readonly

# helpers
devkit mcp --tools
devkit mcp --setup-guide
```

## Connection Priority

Without `--env`, the original per-property merge is preserved: every empty connection property is filled from `DEVKIT_*`, including optional fields even when args are complete. Non-empty properties keep their values. Both `AuthType` and `Connection` can be populated; a non-empty auth selects the modern builder. For ClientSecret, standard ClientId/ClientSecret values take precedence over username/password aliases after merging.

With `--env <id>`, complete explicit connection arguments skip `.env`. Otherwise only the selected `DEVKIT_<id>_*` keys fill missing properties; an explicit `--conn` prevents inheriting auth, and an explicit `--auth` prevents inheriting a connection string. FromPac can use the active PAC profile without `--pacprofile`; AD does not require a separate domain. Neither mode requires `.env` when args suffice without it.

When reading project defaults, `devkit mcp` uses values from the first `.env` found by searching from the resolved `--json` directory (if provided) or from the process working directory upward to the drive root:

- Without `--env`: reads the default `DEVKIT_<FIELD>` keys.
- With `--env <id>` (canonical positive integer such as `1`, `2`, `10`, `100`): reads only `DEVKIT_<id>_<FIELD>` keys from that `.env` file.
- Groups do not need to be consecutive, have no fixed count limit, and are never mixed. If fallback is needed and the `.env` file or selected `DEVKIT_<id>_*` group is missing, the command exits with an error instead of falling back to `DEVKIT_*`.
- OS environment variables are never read for connection values. Keep `.env` local and Git-ignored; commit the MCP client config without secrets.

Selector syntax is validated before `--tools` and `--setup-guide`. Parser `--help` bypasses that command validation (for example, `--env 0 --help` succeeds). Missing file/group or invalid selector returns exit code `2`; missing required URL/credentials in an existing group raises an error and returns `1`.

## Options

| Option | Description |
|---|---|
| `[name]` | Optional MCP server instance display name, for example `devkit-codex` (shown to MCP clients; independent of `--env` and `--profile`). |
| `--env <id>` | Project `.env` fallback connection group ID: selects `DEVKIT_<id>_*` when connection args are missing (default: `DEVKIT_*`). |
| `--transport` | MCP transport type. Default: `stdio`. |
| `--category` | Tool category: `readonly` or `all`. Default: `all`. |
| `--dry-run` | Prevent mutating MCP operations from executing (read operations work normally). |
| `--as-user` | Impersonate a user (systemuserid GUID or email) for the entire session. Requires the connecting user to be a System Administrator — otherwise ignored with a warning. |
| `--setup-guide` | Show the full MCP setup guide (installation, `.env`, per-client configs). |
| `--tools` | List available MCP tools grouped by category (ReadOnly / Mutation). |

Connection options: `--auth` (`Interactive`, `DeviceCode`, `ClientSecret`,
`FromPac`, `OAuth`, `AD`), `--url`, `--clientid`, `--clientsecret`,
`--pacprofile`, `--username`, `--password`, `--domain`, or the legacy
`--conn` string (`--profile` belongs to `DynamicsCrm.DevKit.Cli.json` commands).

## MCP Client Configuration Examples

Use a client-specific instance name so logs and MCP clients can
identify which AI client started the process, and add a second server entry with `--env 1` (and optionally `--dry-run` or `--category readonly`) when connecting to multiple environments simultaneously:

```text
Claude      : devkit mcp devkit-claude                       (.mcp.json)
              devkit mcp --env 1 devkit-claude-2 --dry-run
Codex       : devkit mcp devkit-codex                        (.codex/config.toml)
              devkit mcp --env 1 devkit-codex-2 --dry-run
Copilot     : devkit mcp devkit-copilot                      (.vscode/mcp.json)
              devkit mcp --env 1 devkit-copilot-2 --dry-run
Antigravity : devkit mcp devkit-antigravity                  (.agents/mcp_config.json)
              devkit mcp --env 1 devkit-antigravity-2 --dry-run
ZCode       : devkit mcp devkit-zcode                        (.zcode/config.json)
              devkit mcp --env 1 devkit-zcode-2 --dry-run
```

Reload or restart the MCP client after editing its configuration, then call `whoami` on each server to confirm separate live process IDs (`PID`), `URL`, and `OrganizationId`.

Antigravity also supports plugin-provided MCP configuration at
`.agents/plugins/<plugin>/mcp_config.json` when the plugin is enabled.
The user-level MCP configuration is `~/.gemini/config/mcp_config.json`. Choose one
location for the server and set its `cwd` to the workspace if needed for `.env`
discovery. The setup guide includes a recommended 10-minute client timeout for
Claude Code, Codex, Antigravity and ZCode; VS Code support depends on the agent.
Run `devkit mcp --setup-guide` for configuration snippets.

## Related Pages

- [MCP-Tools](MCP-Tools) — the DevKit MCP tools
- [Connection](Connection) — connection strings and auth types

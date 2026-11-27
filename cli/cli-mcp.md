## Purpose

`devkit mcp` starts the DynamicsCrm.DevKit MCP server for AI agent
integration. It can print command help (`--help`), setup guidance
(`--setup-guide`), and the enabled tool catalog (`--tools`) without connecting.

## Syntax

```powershell
# connection from explicit arguments (no .env required)
devkit mcp --auth ClientSecret --url https://org.crm.dynamics.com --clientid APP_ID --clientsecret SECRET

# connection from the project .env default group (DEVKIT_* values)
devkit mcp devkit-codex

# connection from a numbered project .env group (DEVKIT_1_*, DEVKIT_100_*, ...)
devkit mcp devkit-codex --env 1
devkit mcp devkit-codex --env uat

# helpers
devkit mcp --tools
devkit mcp --help
devkit mcp --setup-guide
```

## Connection Modes

- **Project `.env`**. The instance name and optional `--env <id|alias|default>` select this mode. DevKit searches upward from the working directory for a project `.env`. The selected group becomes the startup connection. Use [connection_list](mcp_connection_list) to discover the configured groups and pass `env` to tools that support it.
- **Explicit arguments**. A configuration flag such as `--auth`, `--conn`, `--dry-run`, or `--as-user` selects one organization and requires complete connection arguments. These flags are mutually exclusive with `--env`. Supply one of `--conn` and `--auth`.

Selector syntax is validated before `--tools` and `--setup-guide`. Parser `--help` bypasses that command validation (for example, `--env 0 --help` succeeds). Missing file/group or invalid selector returns exit code `2`; missing required URL/credentials in an existing group raises an error and returns `1`.

## Options

| Option | Description |
|---|---|
| `[name]` | Optional MCP server instance display name, for example `devkit-codex`. |
| `--env <id\|alias\|default>` | Select the startup group from the project `.env`. |
| `--dry-run` | Block mutations in explicit-argument mode. In project `.env` mode, use the group's `DRY_RUN` key. |
| `--as-user` | Impersonate a user by GUID or email in explicit-argument mode. Requires admin privileges. |
| `--plain` | Use plain output with complete connection arguments. |
| `--setup-guide` | Show the full MCP setup guide (installation, `.env`, per-client configs). |
| `--tools` | List enabled MCP tools alphabetically with their titles. The catalog includes `get_custom_controls`. |
| `--help` | Show usage, examples, and CLI options. |

Connection options: `--auth` (`Interactive`, `DeviceCode`, `ClientSecret`,
`FromPac`, `OAuth`, `AD`), `--url`, `--clientid`, `--clientsecret`,
`--pacprofile`, `--username`, `--password`, `--domain`, or the legacy
`--conn` string (`--profile` belongs to `DynamicsCrm.DevKit.Cli.json` commands).

## MCP Client Configuration Examples

Use a client-specific instance name so logs and MCP clients can
identify which AI client started the process. One server can route tools to multiple configured groups. For a separate instance with a different startup group, pass `--env 1`.

```text
Claude      : devkit mcp devkit-claude                       (.mcp.json)
              devkit mcp devkit-claude-2 --env 1
Codex       : devkit mcp devkit-codex                        (.codex/config.toml)
              devkit mcp devkit-codex-2 --env 1
Copilot     : devkit mcp devkit-copilot                      (.vscode/mcp.json)
              devkit mcp devkit-copilot-2 --env 1
Antigravity : devkit mcp devkit-antigravity                  (.agents/mcp_config.json)
              devkit mcp devkit-antigravity-2 --env 1
ZCode       : devkit mcp devkit-zcode                        (.zcode/config.json)
              devkit mcp devkit-zcode-2 --env 1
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

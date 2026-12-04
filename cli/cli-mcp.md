# DevKit MCP command

`devkit mcp` starts a stdio server for Dataverse. The server writes protocol messages to stdout and logs to stderr. Launch it from the project directory.

## Inspect the CLI offline

```powershell
devkit mcp --tools
devkit mcp --setup-guide
devkit mcp --prompts
devkit mcp --help
```

`--tools` lists enabled tool names and titles. `--setup-guide` prints client configuration and connection group examples. `--prompts` lists built-in playbooks. These commands work without Dataverse credentials. [Tool catalog and request examples](MCP-Tools)

## Project .env mode

Start with an instance name and optionally select a startup group by ID, alias, or `default`.

```powershell
devkit mcp devkit-codex
devkit mcp devkit-codex --env uat
```

DevKit searches upward from the working directory for the nearest `.env`. The unnumbered `DEVKIT_*` group has ID `default`. Numbered groups use positive integers without leading zeros, such as `DEVKIT_1_*`. Aliases start with an ASCII letter, can contain ASCII letters, digits, underscores and hyphens, and must be unique ignoring case. The alias `default` is reserved.

```dotenv
DEVKIT_AUTH_TYPE=FromPac
DEVKIT_PAC_PROFILE=DEV_PROFILE
DEVKIT_ALIAS=dev

DEVKIT_1_AUTH_TYPE=ClientSecret
DEVKIT_1_URL=https://uat.crm.dynamics.com
DEVKIT_1_CLIENT_ID=APP_ID
DEVKIT_1_CLIENT_SECRET=APP_SECRET
DEVKIT_1_ALIAS=uat
DEVKIT_1_DRY_RUN=true
```

A missing or incomplete startup connection stops the server. Other groups connect on first use. Each group has its own authentication and may use a different auth type. Keep `.env` out of Git and restart the server after editing it. [Authentication fields](Connection)

### Client configuration

Merge the server entry below into the project's `.codex/config.toml` for Codex.

```toml
[mcp_servers.dynamicscrm-devkit]
command = "devkit"
args = ["mcp", "devkit-codex"]
startup_timeout_sec = 20
tool_timeout_sec = 600
```

Run `devkit mcp --setup-guide` for the current snippets for Claude Code (`.mcp.json`), VS Code Copilot (`.vscode/mcp.json`), Antigravity (`.agents/mcp_config.json` or `~/.gemini/config/mcp_config.json`), and ZCode (`.zcode/config.json` or `~/.zcode/cli/config.json`). Use the project directory as the working directory.

### Verify the connection in the client

Call [`get_context`](mcp_get_context) with these arguments after starting or reloading the server.

| Arguments | Result with the sample groups |
|---|---|
| `{"action":"connections"}` | Lists configured groups and their effective dry-run policy without opening the other connections. |
| `{"action":"whoami"}` | Verifies the startup organization and user. |
| `{"action":"whoami","env":"uat"}` | Verifies group `1` and its dry-run policy. |

Pass the group ID or alias as `env` on each Dataverse call. Omit it to use the startup group. `get_context(action='connections')` and `read_instruction` take no group selector. To make calls without `env` use UAT, add `"--env", "uat"` to the client args and reload.

## Args-only mode

Supply one of `--auth` with its required options and `--conn` with a complete connection string.

```powershell
devkit mcp devkit-codex --auth FromPac --pacprofile DEV_PROFILE --dry-run
devkit mcp --auth ClientSecret --url https://org.crm.dynamics.com --clientid APP_ID --clientsecret APP_SECRET
```

Any explicit connection or policy option other than `--env` selects args-only mode, even a default or empty value. This mode serves one organization and skips `.env` discovery. Combining `--env` with an args-only option is an error.

| Option | Purpose |
|---|---|
| `--auth` | Select `Interactive`, `DeviceCode`, `ClientSecret`, `FromPac`, `OAuth`, or `AD`. |
| `--url`, `--clientid`, `--clientsecret`, `--pacprofile`, `--username`, `--password`, `--domain` | Supply fields for the selected authentication type. |
| `--conn` | Use a complete Dataverse connection string. |
| `--dry-run` | Block Dataverse mutations at execution time. |
| `--as-user` | Impersonate by GUID or email. Requires System Administrator. |
| `--bypass-elicitation` | Set the operator fallback for clients without Elicitation form support. |
| `--plain` | Use plain output. |

## Dry-run and confirmation

Dry-run is a startup policy. In `.env` mode, the selected group's `DRY_RUN` takes precedence, then `DEVKIT_DRY_RUN`, then `false`. Set args-only dry-run with `--dry-run`. The catalog stays available, and reads and supported previews still work. Individual tool calls cannot override dry-run. A tool can still write local files, such as a query export.

Selected destructive and one-way operations request user approval through an MCP Elicitation form. The user responds in the client. A declined, cancelled, or unavailable form stops that attempt. Dry-run and action-specific validation are still enforced.

For clients without form support, the operator can opt into the fallback at startup with the group's `BYPASS_ELICITATION` key, falling back to `DEVKIT_BYPASS_ELICITATION` and then to `false`. Args-only mode uses `--bypass-elicitation`. The setting has no effect when the client advertises form support, even if the form request later fails. It is a server setting and is absent from tool arguments. `AS_USER` applies to its own group and is checked when that group connects.

## Related pages

- [MCP tools, resources, and migration](MCP-Tools)
- [Dataverse connection options](Connection)

## Purpose

`devkit mcp` starts the DynamicsCrm.DevKit MCP server over stdio for AI agent
integration. Without connecting to Dataverse, it can print command help
(`--help`), setup guidance (`--setup-guide`), the enabled 14-tool catalog
(`--tools`), and the 8 built-in prompt playbooks (`--prompts`).

## Syntax

```powershell
# connection from explicit arguments (args-only mode; no .env required)
devkit mcp --auth ClientSecret --url https://org.crm.dynamics.com --clientid APP_ID --clientsecret SECRET

# connection from the project .env default group (DEVKIT_* values)
devkit mcp devkit-codex

# connection from a numbered or aliased project .env group (DEVKIT_1_*, DEVKIT_100_*, ...)
devkit mcp devkit-codex --env 1
devkit mcp devkit-codex --env uat

# offline helpers (no Dataverse connection)
devkit mcp --tools
devkit mcp --prompts
devkit mcp --setup-guide
devkit mcp --help
```

## Connection Modes

- **Project `.env` mode**. The optional instance name and optional `--env <id|alias|default>` select this mode. DevKit searches upward from the working directory for a project `.env`. The selected group becomes the startup connection, and all other configured groups in that `.env` connect lazily on first use. Call [`get_context`](mcp_get_context) with `{"action":"connections"}` to list configured groups offline, and pass `env` on Dataverse tool calls to target another group.
- **Args-only mode**. Any explicit configuration flag — including `--auth`, `--conn`, `--dry-run`, `--bypass-elicitation`, `--as-user`, or `--plain` — selects one organization, requires complete connection arguments, and never reads `.env`. These flags are mutually exclusive with `--env`. Supply one of `--conn` or `--auth`.

Selector syntax is validated before `--tools`, `--prompts`, and `--setup-guide`. Parser `--help` bypasses that command validation (for example, `--env 0 --help` succeeds). Missing file/group or invalid selector returns exit code `2`; missing required URL/credentials in an existing group raises an error and returns `1`.

## Options

| Option | Description |
|---|---|
| `[name]` | Optional MCP server instance display name, for example `devkit-codex`. |
| `--env <id\|alias\|default>` | Select the startup group from the project `.env`. Cannot be combined with other configuration options. |
| `--dry-run` | Block mutations in args-only mode. In project `.env` mode, use the group's `DRY_RUN` key (falls back to `DEVKIT_DRY_RUN`, then `false`). |
| `--bypass-elicitation` | Args-only opt-in fallback allowing Elicitation-gated actions ONLY when the MCP client does not support `Elicitation.Form`. Ignored whenever the client supports Elicitation. In project `.env` mode, use the group's `BYPASS_ELICITATION` key. |
| `--as-user` | Impersonate a user by GUID or email in args-only mode. Requires admin privileges. In project `.env` mode, use the group's `AS_USER` key. |
| `--plain` | Use plain output. When starting MCP, selects args-only mode and requires complete connection arguments (in `.env` mode, use `DEVKIT_NO_COLOR`). |
| `--setup-guide` | Show the full MCP setup guide (`.env` groups, per-client configs, verification). |
| `--tools` | List all 14 enabled MCP tools alphabetically with their titles. |
| `--prompts` | List all 8 built-in MCP prompt playbooks alphabetically with their titles. |
| `--help` | Show usage, examples, and CLI options. |

Connection options: `--auth` (`Interactive`, `DeviceCode`, `ClientSecret`,
`Certificate`, `DefaultAzure`, `ManagedIdentity`, `WorkloadIdentity`,
`AccessToken`, `FromPac`, `OAuth`, `AD`), `--url`, `--clientid`, `--clientsecret`,
`--accesstoken`, `--tenantid`, `--certthumbprint`, `--certpath`,
`--certpassword`, `--certstore`, `--pacprofile`, `--username`, `--password`,
`--domain`, or the legacy `--conn` string (`--profile` belongs to
`DynamicsCrm.DevKit.Cli.json` commands).

## Dry-Run and Confirmation

- **Startup dry-run**: Dry-run is configured at startup (`--dry-run` in args-only mode, or `DEVKIT_DRY_RUN=true` / `DEVKIT_<id>_DRY_RUN=true` in `.env` mode). Read-only actions stay available, while mutating actions are blocked and return a `[DryRun]` preview where supported.
- **Interactive MCP Elicitation**: Destructive, high-impact, and one-way operations (such as deleting tables, columns, global choices, forms, views, apps, roles, solutions, or records; enabling one-way table capabilities; importing solutions; removing active layers; disabling org auditing/search; or irreversible Recycle Bin / audit purges) request explicit user approval via MCP `Elicitation.Form` (with two-factor confirmation for irreversible operations).
- **Non-Elicitation client fallback**: If an MCP client does not support `Elicitation.Form`, Elicitation-gated actions are blocked by default. Operators can explicitly opt in with `--bypass-elicitation` (args-only) or `BYPASS_ELICITATION=true` (`.env` group). This fallback is completely ignored whenever the client supports Elicitation and is never exposed to AI tools.
- **Pre-delete backups and undo**: Supported destructive actions save an Envelope v2 backup under `.devkit/{envId}/...` before deleting so changes can be reverted via `action='undo'` and `payload.backup_path`.

## Built-in Prompts

Run `devkit mcp --prompts` to list the 8 built-in prompt playbooks exposed by the server:

| Prompt | Title |
|---|---|
| `debug_plugin_error` | Debug Dataverse plugin error end-to-end |
| `dynamic_ribbon_flyout` | Build a dynamic Ribbon FlyoutAnchor (Entity or Global ApplicationRibbon) |
| `entity_erd` | Generate Mermaid ERD and schema summary |
| `impact_analysis` | Column or table impact analysis (Where-Used) |
| `pre_release_audit` | Pre-release solution audit and cross-env diff |
| `scaffold_dialog` | Design a native Dataverse dialog (type 8) |
| `scaffold_mda_module` | Scaffold a Model-Driven App module |
| `security_troubleshoot` | Troubleshoot Dataverse user record access |

## MCP Resources and Instructions

- **4 XML Schema MCP resources** (`resources/read`): `schema://fetchxml`, `schema://formxml`, `schema://layoutxml`, and `schema://dialogxml`.
- **14 embedded `docs://` instruction guides** (`read_instruction`): `docs://` guides are intentionally not registered as MCP resources. Read specific H2 sections on demand with [`read_instruction`](mcp_read_instruction) by passing both `name` and exact snake_case `section` key(s) listed in the target tool's description.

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

Reload or restart the MCP client after editing its configuration, then call [`get_context`](mcp_get_context) with `{"action":"connections"}` and `{"action":"whoami"}` on each server to confirm separate live process IDs (`PID`), `URL`, `OrganizationId`, and effective policy.

Antigravity also supports plugin-provided MCP configuration at
`.agents/plugins/<plugin>/mcp_config.json` when the plugin is enabled.
The user-level MCP configuration is `~/.gemini/config/mcp_config.json`. Choose one
location for the server and set its `cwd` to the workspace if needed for `.env`
discovery. The setup guide includes a recommended 10-minute client timeout for
Claude Code, Codex, Antigravity and ZCode; VS Code support depends on the agent.
Run `devkit mcp --setup-guide` for copy-ready configuration snippets.

## Related Pages

- [MCP-Tools](MCP-Tools) — the 14 consolidated DevKit MCP tools and legacy migration map
- [Connection](Connection) — connection strings, `.env` groups, and auth types

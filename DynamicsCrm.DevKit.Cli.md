`DynamicsCrm.DevKit.Cli` is the `devkit` .NET global tool. It runs Dataverse automation outside Visual Studio and is also the host for the MCP server.

Install or update it with:

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Cli
dotnet tool update --global DynamicsCrm.DevKit.Cli
```

## Command Syntax

Use the command's help to see which options it accepts.

```powershell
devkit --help
devkit <command> --help
```

The CLI also converts legacy `/arg:value` arguments to the modern form so existing generated scripts can continue to run.

## Active Commands

| Command | Purpose | Config section |
|---|---|---|
| `generator` | Generate C#, JavaScript, and TypeScript files from Dataverse metadata. | `generators` |
| `server` | Deploy plugins, workflow activities, Custom APIs, custom actions, data providers, assemblies, and plugin packages; create data source entities. | `servers`, `plugins`, `workflows`, `dataproviders`, `datasources` |
| `webresource` | Deploy (default `--type upload`) or download (`--type download`) web resources. | `webresources`, `downloadwebresources` |
| `modelbuilder` | Generate early-bound classes using PAC ModelBuilder. | `modelbuilders` |
| `solution` | Extract or pack Dataverse solutions using Power Platform CLI. | `solutionpackagers` |
| `report` | Report operations selected by `--type`: `dataset` (manage FetchXML datasets in a .rdl), `upload`, `download`. | `downloadreports`, `uploadreports` |
| [`new-project`](cli-new-project) | Add a template project to an existing solution. | CLI options |
| [`new-item`](cli-new-item) | Add a template item to a project. | CLI options and optional named `customTemplates` |
| `mcp` | Start the MCP server for AI-assisted Dataverse work. | command options only |

## Compatibility Commands

These commands still exist for old scripts, but new docs and new generated scripts should use the active command names.

| Compatibility command | Current command |
|---|---|
| `plugin` | `server` |
| `workflow` | `server` |
| `dataprovider` | `server` |
| `proxytype` | `modelbuilder` |
| `legacy-solution` | `solution` |
| `downloadwebresource` | `webresource --type download` |
| `downloadreport` | `report --type download` |
| `uploadreport` | `report --type upload` |
| `datasource` | `server --type datasources` |

## Common Options

| Option | Description |
|---|---|
| `--json` | Path to `DynamicsCrm.DevKit.Cli.json`. If the path is relative and not found in the current directory, the CLI searches parent directories for the file name. |
| `--profile` | Profile name inside the matching JSON section. |
| `--conn` | Full Dataverse connection string. |
| `--auth` | Auth type: `Interactive`, `DeviceCode`, `ClientSecret`, `FromPac`, `OAuth`, or `AD`. |
| `--url` | Dataverse environment URL. Required for modern auth except `FromPac`. |
| `--clientid` | Azure AD application client ID. |
| `--clientsecret` | Azure AD client secret. |
| `--pacprofile` | PAC CLI profile name for `FromPac`. |
| `--username` | Username for legacy `OAuth` or `AD`. |
| `--password` | Password for legacy `OAuth` or `AD`. |
| `--domain` | Domain for on-premises `AD`. |
| `--plain` | Disable rich console formatting. |

## Auth Priority

Connection values are resolved in this order:

1. Command-line options.
2. Project `.env` file found from the `DynamicsCrm.DevKit.Cli.json` folder or current directory upward.
3. Empty values.

MCP uses one connection source per invocation. Start with an instance name and optional `--env` to load project `.env` groups, or pass complete connection arguments for one organization. [MCP options](cli-mcp)

The project `.env` uses these keys.

| Variable | Matches |
|---|---|
| `DEVKIT_CONNECTION` | `--conn` |
| `DEVKIT_AUTH_TYPE` | `--auth` |
| `DEVKIT_URL` | `--url` |
| `DEVKIT_CLIENT_ID` | `--clientid` |
| `DEVKIT_CLIENT_SECRET` | `--clientsecret` |
| `DEVKIT_PAC_PROFILE` | `--pacprofile` |
| `DEVKIT_USERNAME` | `--username` |
| `DEVKIT_PASSWORD` | `--password` |
| `DEVKIT_DOMAIN` | `--domain` |

`Interactive` and `DeviceCode` use the Microsoft-provided public client ID by default unless you explicitly pass `--clientid`.

## Examples

List the scaffolding catalogs without a Dataverse connection.

```powershell
devkit new-project list
devkit new-item list
```

The two catalogs include `DataverseTest`. Follow the walkthrough to create a test project and add a Server test class on the same solution. [Dataverse Test Project](Dataverse-Test-Project-Template#cli)

Deploy server-side code with a PAC profile:

```powershell
devkit server --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile DEBUG
```

Deploy server-side code with a service principal:

```powershell
devkit server --auth ClientSecret --url https://org.crm.dynamics.com --clientid 00000000-0000-0000-0000-000000000000 --clientsecret "<secret>" --json DynamicsCrm.DevKit.Cli.json --profile DEBUG
```

Deploy one web resource file:

```powershell
devkit webresource --auth FromPac --pacprofile DEV --file .\js\account.js --webresource new_/js/account.js
```

Generate TypeScript form files:

```powershell
devkit generator --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile TS-FORM
```

Generate early-bound classes:

```powershell
devkit modelbuilder --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile ALL
```

Pack a solution:

```powershell
devkit solution --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile Pack-Unmanaged
```

Start MCP from the project directory and list the available tools and prompts with the offline commands.

```powershell
devkit mcp devkit-codex
devkit mcp --tools
devkit mcp --prompts
```

In the client, call `get_context` with `{"action":"whoami"}` to verify the startup environment.

## Related Pages

* [CLI](CLI)
* [CLI Commands](CLI-Commands)
* [MCP Tools](MCP-Tools)
* [DynamicsCrm.DevKit.Cli.json](DynamicsCrm.DevKit.Cli.json)
* [Connection](Connection)

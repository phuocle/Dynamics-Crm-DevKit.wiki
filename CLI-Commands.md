`devkit` is the command-line tool for DynamicsCrm.DevKit automation. It supports code generation, Dataverse server component deployment, web resource deployment, solution packaging, report operations, data source creation, and MCP server hosting for AI agents.

## Commands

| Command | Status | Purpose | Documentation |
|---|---|---|---|
| `generator` | Current | Generate C# late-bound classes, JavaScript form typings, and Web API helper code from Dataverse metadata. | [cli-generator](cli-generator) |
| `server` | Current | Deploy plugins, workflows, custom actions, custom APIs, and data providers; create data source entities (`--type datasources`). | [cli-server](cli-server) |
| `webresource` | Current | Deploy web resources (default `--type upload`) or download them from a solution (`--type download`). | [cli-webresource](cli-webresource) |
| `modelbuilder` | Current | Generate early-bound classes through PAC ModelBuilder. | [cli-modelbuilder](cli-modelbuilder) |
| `solution` | Current | Extract or pack Dataverse solutions through PAC CLI. | [cli-solution](cli-solution) |
| `report` | Current | Report operations selected by `--type`: `dataset` (manage FetchXML datasets in a .rdl), `upload`, `download`. | [cli-report](cli-report) |
| `new-project` | Current | Scaffold a DevKit project template (Shared, Console, Server, ...) into the required solution. | [cli-new-project](cli-new-project) |
| `new-item` | Current | Scaffold a DevKit item template (LateBound, Plugin, ...) into the required project; always connects to Dataverse first. | [cli-new-item](cli-new-item) |
| `downloadreport` | Deprecated | Compatibility alias that redirects to `report --type download`. | [cli-downloadreport-deprecated](cli-downloadreport-deprecated) |
| `uploadreport` | Deprecated | Compatibility alias that redirects to `report --type upload`. | [cli-uploadreport-deprecated](cli-uploadreport-deprecated) |
| `downloadwebresource` | Deprecated | Compatibility alias that redirects to `webresource --type download`. | [cli-downloadwebresource-deprecated](cli-downloadwebresource-deprecated) |
| `datasource` | Deprecated | Compatibility alias that redirects to `server --type datasources`. | [cli-datasource-deprecated](cli-datasource-deprecated) |
| `mcp` | Current | Start the DevKit MCP server or list/setup MCP tools. | [cli-mcp](cli-mcp) |
| `plugin` | Deprecated | Compatibility alias for server deployment with `plugins` profile type. Use `server`. | [cli-plugin-deprecated](cli-plugin-deprecated) |
| `workflow` | Deprecated | Compatibility alias for server deployment with `workflows` profile type. Use `server`. | [cli-workflow-deprecated](cli-workflow-deprecated) |
| `dataprovider` | Deprecated | Compatibility alias for server deployment with `dataproviders` profile type. Use `server`. | [cli-dataprovider-deprecated](cli-dataprovider-deprecated) |
| `proxytype` | Deprecated | Compatibility command that redirects to `modelbuilder`. | [cli-proxytype-deprecated](cli-proxytype-deprecated) |
| `legacy-solution` | Deprecated | Compatibility command that redirects to `solution`. | [cli-legacy-solution-deprecated](cli-legacy-solution-deprecated) |

## Common Options

Most commands inherit these options from the shared DevKit command base:

| Option | Description |
|---|---|
| `--conn` | Dataverse connection string. |
| `--json` | Path to `DynamicsCrm.DevKit.Cli.json`. |
| `--profile` | Profile name inside the JSON section used by the command. |
| `--auth` | Authentication type: `Interactive`, `DeviceCode`, `ClientSecret`, `FromPac`, `OAuth`, or `AD`. |
| `--url` | Dataverse environment URL. |
| `--clientid` | Azure AD application client ID. |
| `--clientsecret` | Azure AD client secret. |
| `--pacprofile` | PAC CLI authentication profile name or index. |
| `--username` | Username for OAuth authentication. |
| `--password` | Password for OAuth authentication. |
| `--domain` | Domain for AD/on-premises authentication. |
| `--sdk-login` | Use the legacy SDK login dialog. |

## Legacy Argument Conversion

The CLI still accepts older `/type:<task>` style invocations and converts them to the current command names where possible. New scripts should use the command names above directly.

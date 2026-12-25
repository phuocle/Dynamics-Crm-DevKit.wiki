`devkit` is the command-line tool for DynamicsCrm.DevKit automation. It scaffolds projects and items and supports code generation, Dataverse deployment, solution packaging, report operations, and MCP server hosting.

## Commands

| Command | Status | Purpose | Documentation |
|---|---|---|---|
| `generator` | Current | Generate C# late-bound classes, JavaScript form typings, and Web API helper code from Dataverse metadata. | [cli-generator](cli-generator) |
| `server` | Current | Deploy plugins, workflows, custom actions, custom APIs, and data providers; create data source entities (`--type datasources`); unregister components (`--type unregister`); manage plugin managed identities (`--type managedidentity`). | [cli-server](cli-server) |
| `webresource` | Current | Deploy web resources (default `--type upload`) or download them from a solution (`--type download`). | [cli-webresource](cli-webresource) |
| `modelbuilder` | Current | Generate early-bound classes through PAC ModelBuilder. | [cli-modelbuilder](cli-modelbuilder) |
| `solution` | Current | Extract or pack Dataverse solutions through PAC CLI. | [cli-solution](cli-solution) |
| `pcf` | Current | Build, package, deploy, or safely remove PCF custom controls (`build`, `package`, `deploy`, `remove`; supports `--dry-run`). | [cli-pcf](cli-pcf) |
| `report` | Current | Report operations selected by `--type`: `dataset` (manage FetchXML datasets in a .rdl), `upload`, `download`. | [cli-report](cli-report) |
| `new-project` | Current | Scaffold a DevKit project (Shared, Server, DataverseTest, …) in a solution. | [cli-new-project](cli-new-project) |
| `new-item` | Current | Scaffold a DevKit item (LateBound, Plugin, DataverseTest, …) in a project. | [cli-new-item](cli-new-item) |
| `auth` | Current | Authentication utilities (`devkit auth cert` generates self-signed `.cer`/`.pfx` certificates for `Certificate` auth). | [Connection](Connection) |
| `tool` | Current | Utility subcommands (`doc`, `doc-code`, `nuglify`, `coverage-to-xml`, `solution-layer`). | [Tools](Tools) |
| `downloadreport` | Deprecated | Compatibility alias that redirects to `report --type download`. | [cli-downloadreport-deprecated](cli-downloadreport-deprecated) |
| `uploadreport` | Deprecated | Compatibility alias that redirects to `report --type upload`. | [cli-uploadreport-deprecated](cli-uploadreport-deprecated) |
| `downloadwebresource` | Deprecated | Compatibility alias that redirects to `webresource --type download`. | [cli-downloadwebresource-deprecated](cli-downloadwebresource-deprecated) |
| `datasource` | Deprecated | Compatibility alias that redirects to `server --type datasources`. | [cli-datasource-deprecated](cli-datasource-deprecated) |
| `mcp` | Current | Start the DevKit MCP server, list tools/prompts, or print the setup guide. | [cli-mcp](cli-mcp) |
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
| `--auth` | Authentication type: `Interactive`, `DeviceCode`, `ClientSecret`, `Certificate` (alias `ClientCertificate`), `DefaultAzure`, `ManagedIdentity`, `WorkloadIdentity`, `AccessToken`, `FromPac`, `OAuth`, or `AD`. |
| `--url` | Dataverse environment URL (Sovereign Clouds auto-detected). |
| `--clientid` | Microsoft Entra ID application client ID (or User-Assigned Managed Identity client ID). |
| `--clientsecret` | Microsoft Entra ID client secret. |
| `--accesstoken` | Pre-acquired Dataverse OAuth2 bearer access token (for `AccessToken` auth). |
| `--tenantid` | Optional Microsoft Entra ID tenant ID. |
| `--certthumbprint` | X.509 certificate thumbprint in the OS certificate store (for `Certificate` auth). |
| `--certpath` | Path to a `.pfx`/`.p12` or `.pem` certificate file (for `Certificate` auth). |
| `--certpassword` | Optional password for `.pfx`/`.p12` certificate file. |
| `--certstore` | Certificate store name for thumbprint lookup (default: `My`). |
| `--pacprofile` | PAC CLI authentication profile name or index. |
| `--username` | Username for OAuth or AD authentication. |
| `--password` | Password for OAuth or AD authentication. |
| `--domain` | Domain for AD/on-premises authentication. |
| `--sdk-login` | Legacy compatibility flag. |
| `--plain` | Use plain text output. For scaffolding, this also disables prompts. |

Normal commands use explicit connection options and fill missing fields from the project `.env`. See the connection reference and the MCP-specific configuration modes. [Connection](Connection) · [MCP](cli-mcp)

## Scaffolding

```powershell
devkit new-project list
devkit new-item list
```

These catalogs work offline and show the IDs to pass to `--type`. Both commands include `DataverseTest`. For a project-and-item example in the same solution, see the CLI walkthrough. [Dataverse Test Project](Dataverse-Test-Project-Template#cli)

## Legacy Argument Conversion

The CLI still accepts older `/type:<task>` style invocations and converts them to the current command names where possible. New scripts should use the command names above directly.

Use `new-project` and `new-item` in scripts that previously used the combined `devkit new` command.

DynamicsCrm.DevKit supports eleven Dataverse authentication types across CLI/MCP and the VSIX connection model:

* The VSIX stores named connections in `DynamicsCrm.DevKit.json` at the Visual Studio solution root.
* Normal CLI commands accept `--conn`, explicit `--auth` options, or project `.env` values. `devkit mcp` uses mutually exclusive modes: project `.env` mode (supporting one or more numbered/aliased groups) or args-only mode (complete connection arguments, skipping `.env`). OS environment variables are not read for connection values.
* `FromPac` reuses an existing Power Platform CLI authentication profile.

## Connection Types

| Type | Required values | Best for |
|---|---|---|
| `ClientSecret` | `Url`, `ClientId`, `ClientSecret` | CI/CD, service principals, shared automation, unattended deployment. |
| `Certificate` | `Url`, `ClientId`, `CertThumbprint` or `CertPath` (optional `TenantId`, `CertPassword`, `CertStore`) | Enterprise unattended automation where client secrets are prohibited (alias: `ClientCertificate`). Generate self-signed certs with `devkit auth cert`. |
| `DefaultAzure` | `Url` (optional `TenantId`) | Seamless credential discovery across local `az login` / Visual Studio and Azure-hosted environments. |
| `ManagedIdentity` | `Url` (optional `ClientId`) | Azure VM, Dev Box, container, and self-hosted build agents with System- or User-Assigned Managed Identity (CLI/MCP only). |
| `WorkloadIdentity` | `Url` (optional `TenantId`, `ClientId`) | Secretless CI/CD via GitHub Actions or Azure DevOps OIDC federated credentials (CLI/MCP only). |
| `AccessToken` | `Url`, `AccessToken` | External or custom OAuth2 token acquisition pipelines where a bearer token is already obtained. |
| `Interactive` | `Url` (optional `TenantId`) | Local developer login through the default browser. Supports MFA and Conditional Access. |
| `DeviceCode` | `Url` (optional `TenantId`) | Remote/headless development where the login must be completed in another browser. |
| `FromPac` | Optional `PacProfile` (defaults to active PAC profile) | Local development that should reuse an existing `pac auth` profile. |
| `OAuth` | `Url`, `UserName`, `Password` | Legacy username/password authentication. |
| `AD` | `Url`, `UserName`, `Password` | On-premises Dynamics CRM with Active Directory credentials. |

## VSIX Connections

Open the DynamicsCrm.DevKit connection dialog from Visual Studio, choose a connection type, enter the required values, then click **Check Connection**. A successful check saves the connection and makes it available in the **Saved Connections** dropdown.

### Use project .env

Enable **Use project .env** when you want the VSIX to validate the connection with the values you entered, then store those values in the solution-level `.env` file instead of writing credentials into `DynamicsCrm.DevKit.json`.

When this option is enabled:

* The VSIX updates the matching `DEVKIT_*` keys in the project `.env` file after **Check Connection** succeeds.
* The saved connection remains visible in **Saved Connections** with a `[Project .env]` suffix.
* `DynamicsCrm.DevKit.json` stores only the connection name, type, and `UseProjectEnvironment` marker.
* Generated `.bat` files omit connection arguments and rely on the CLI to read the project `.env` at runtime.
* Creating `DynamicsCrm.DevKit.Cli.json` also creates `.env` in the same solution root if it does not already exist.
* Creating `.env` also creates `.env.example`, and DevKit adds the absolute `.env` path to the nearest `.gitignore` when one is found.
* A project `.env` currently supports one active DevKit connection. If `.env` already contains non-empty `DEVKIT_*` connection values, the VSIX does not overwrite them when creating another project `.env` connection.

The VSIX reads and writes `DynamicsCrm.DevKit.json` in the solution root. The current connection schema is:

```json
{
  "DefaultCrmConnection": "DEV",
  "CrmConnections": [
    {
      "Name": "DEV",
      "Type": "ClientSecret",
      "Url": "https://org.crm.dynamics.com",
      "ClientId": "00000000-0000-0000-0000-000000000000",
      "ClientSecret": "encrypted-or-plain-secret"
    },
    {
      "Name": "PAC",
      "Type": "FromPac",
      "Url": "https://org.crm.dynamics.com",
      "PacProfile": "DEV"
    },
    {
      "Name": "DEV-PROJECT",
      "Type": "ClientSecret",
      "UseProjectEnvironment": true
    }
  ]
}
```

Project `.env` example:

```dotenv
DEVKIT_AUTH_TYPE=ClientSecret
DEVKIT_URL=https://org.crm.dynamics.com
DEVKIT_CLIENT_ID=00000000-0000-0000-0000-000000000000
DEVKIT_CLIENT_SECRET=<secret>
```

Project `.env.example` is created with safe placeholder values and is intended to be committed. The real `.env` contains local secrets and should not be committed.

> [!IMPORTANT]
> `DynamicsCrm.DevKit.json` and `.env` are text files. When the VSIX saves a normal connection, `Password` and `ClientSecret` values are encrypted before they are written, but this is convenience encryption, not a secret vault. The encryption and decryption implementation is part of the public project source code, so anyone with access to this repository can study how the values are decoded. Use this feature with your own risk, keep real credentials out of shared repositories when possible, and prefer `Interactive`, `DeviceCode`, `FromPac`, project `.env`, per-user environment variables, or CI/CD secret storage for sensitive environments.
>
> DevKit-generated `.bat` files can also contain saved connection arguments. For `ClientSecret`, `OAuth`, and `AD` connections that do not use project `.env`, generated batch commands store password or client secret values in encrypted CLI arguments, but those files are still text files and should be treated as sensitive. Review generated `.bat` files before committing them. Connections marked with `UseProjectEnvironment` generate `.bat` commands without connection arguments.

## CLI Connections

The CLI resolves connection values in this order:

1. Explicit command-line arguments.
2. Project `.env` file found from the `DynamicsCrm.DevKit.Cli.json` folder or current directory upward.
3. Empty values, which usually fail validation.

The `devkit mcp` command uses mutually exclusive configuration sources (never OS environment variables):

1. **Project `.env` mode** (instance name and optional `--env <id|alias|default>`): searches upward from the launch directory for `.env` and supports multiple connection groups (`DEVKIT_*` for `default`, `DEVKIT_<id>_*` for numbered groups, plus `ALIAS`, `DRY_RUN`, `BYPASS_ELICITATION`, `AS_USER`, and `DEVKIT_NO_COLOR`).
2. **Args-only mode** (any explicit configuration option such as `--auth`, `--conn`, `--dry-run`, `--bypass-elicitation`, `--as-user`, or `--plain`): serves one organization, requires complete connection arguments, skips `.env`, and cannot be combined with `--env`.

See [CLI MCP command](cli-mcp) or run `devkit mcp --setup-guide` for multi-group `.env` examples.

`--conn` has priority when you provide a full Dataverse connection string. Otherwise use `--auth` with the matching fields.

| CLI option | Environment variable | Purpose |
|---|---|---|
| `--conn` | `DEVKIT_CONNECTION` | Full Dataverse connection string. |
| `--auth` | `DEVKIT_AUTH_TYPE` | `Interactive`, `DeviceCode`, `ClientSecret`, `Certificate` (`ClientCertificate`), `DefaultAzure`, `ManagedIdentity`, `WorkloadIdentity`, `AccessToken`, `FromPac`, `OAuth`, or `AD`. |
| `--url` | `DEVKIT_URL` | Dataverse environment URL (Sovereign Clouds auto-detected). Not required for `FromPac`. |
| `--clientid` | `DEVKIT_CLIENT_ID` | Microsoft Entra ID application client ID (or User-Assigned Managed Identity client ID). |
| `--clientsecret` | `DEVKIT_CLIENT_SECRET` | Microsoft Entra ID client secret. |
| `--accesstoken` | `DEVKIT_ACCESS_TOKEN` | Pre-acquired Dataverse OAuth2 bearer access token for `AccessToken`. |
| `--tenantid` | `DEVKIT_TENANT_ID` | Optional Microsoft Entra ID tenant ID. |
| `--certthumbprint` | `DEVKIT_CERT_THUMBPRINT` | X.509 certificate thumbprint in the OS certificate store for `Certificate`. |
| `--certpath` | `DEVKIT_CERT_PATH` | Path to a `.pfx`/`.p12` or `.pem` certificate file for `Certificate`. |
| `--certpassword` | `DEVKIT_CERT_PASSWORD` | Optional password for `.pfx`/`.p12` certificate file. |
| `--certstore` | `DEVKIT_CERT_STORE` | OS certificate store name when using `--certthumbprint` (default: `My`). |
| `--pacprofile` | `DEVKIT_PAC_PROFILE` | PAC CLI profile name or 1-based index for `FromPac`. |
| `--username` | `DEVKIT_USERNAME` | Username for `OAuth` or `AD`. |
| `--password` | `DEVKIT_PASSWORD` | Password for `OAuth` or `AD`. |
| `--domain` | `DEVKIT_DOMAIN` | On-premises AD domain. |

Examples:

```powershell
devkit server --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile DEBUG

devkit server --auth ClientSecret --url https://org.crm.dynamics.com --clientid 00000000-0000-0000-0000-000000000000 --clientsecret "<secret>" --json DynamicsCrm.DevKit.Cli.json --profile DEBUG

devkit server --conn "AuthType=OAuth;Url=https://org.crm.dynamics.com;Username=user@contoso.com;Password=<password>;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=app://58145B91-0C36-4500-8554-080854F2AC97;LoginPrompt=Auto" --json DynamicsCrm.DevKit.Cli.json --profile DEBUG

devkit server --json DynamicsCrm.DevKit.Cli.json --profile DEBUG
```

The last example relies on project `.env` values. This is the command shape generated by VSIX `.bat` templates when the selected connection uses **Use project .env**.

## FromPac Notes

`FromPac` requires a PAC CLI profile:

```powershell
pac auth list
```

Use the profile name with `--pacprofile`. The profile must have an active Dataverse environment URL. If PAC only has `https://service.powerapps.com/`, select an environment with PAC CLI before using DevKit.

## Template Notes

Some generated project types cannot use every authentication flow:

* Console project templates on .NET Framework should not use `DeviceCode` or `FromPac`.
* Console Core project templates should not use `AD`.
* UI Test project templates use EasyRepro browser login and require an `OAuth` username/password connection.

The VSIX validates these combinations when a project is created.

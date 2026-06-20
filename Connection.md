DynamicsCrm.DevKit supports six Dataverse connection types. The same connection model is used by the VSIX and the CLI, but each host supplies values differently:

* The VSIX stores named connections in `DynamicsCrm.DevKit.json` at the Visual Studio solution root.
* The CLI accepts `--conn`, explicit `--auth` options, or `DEVKIT_*` environment variables.
* `FromPac` reuses an existing Power Platform CLI authentication profile.

## Connection Types

| Type | Required values | Best for |
|---|---|---|
| `ClientSecret` | `Url`, `ClientId`, `ClientSecret` | CI/CD, service principals, shared automation, unattended deployment. |
| `Interactive` | `Url` | Local developer login through the default browser. Supports MFA and Conditional Access. |
| `DeviceCode` | `Url` | Remote/headless development where the login must be completed in another browser. |
| `FromPac` | `PacProfile` | Local development that should reuse an existing `pac auth` profile. |
| `OAuth` | `Url`, `UserName`, `Password` | Legacy username/password authentication. |
| `AD` | `Url`, `UserName`, `Password` | On-premises Dynamics CRM with Active Directory credentials. |

## VSIX Connections

Open the DynamicsCrm.DevKit connection dialog from Visual Studio, choose a connection type, enter the required values, then click **Check Connection**. A successful check saves the connection and makes it available in the **Saved Connections** dropdown.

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
    }
  ]
}
```

> [!IMPORTANT]
> `DynamicsCrm.DevKit.json` is a text file. When the VSIX saves a connection, `Password` and `ClientSecret` values are encrypted before they are written, but this is convenience encryption, not a secret vault. The encryption and decryption implementation is part of the public project source code, so anyone with access to this repository can study how the values are decoded. Use this feature with your own risk, keep real credentials out of shared repositories when possible, and prefer `Interactive`, `DeviceCode`, `FromPac`, environment variables, or CI/CD secret storage for sensitive environments.
>
> DevKit-generated `.bat` files can also contain saved connection arguments. For `ClientSecret`, `OAuth`, and `AD` connections, generated batch commands store password or client secret values in encrypted CLI arguments, but those files are still text files and should be treated as sensitive. Review generated `.bat` files before committing them.

## CLI Connections

The CLI resolves connection values in this order:

1. Explicit command-line arguments.
2. `DEVKIT_*` environment variables.
3. Empty values, which usually fail validation.

`--conn` has priority when you provide a full Dataverse connection string. Otherwise use `--auth` with the matching fields.

| CLI option | Environment variable | Purpose |
|---|---|---|
| `--conn` | `DEVKIT_CONNECTION` | Full Dataverse connection string. |
| `--auth` | `DEVKIT_AUTH_TYPE` | `Interactive`, `DeviceCode`, `ClientSecret`, `FromPac`, `OAuth`, or `AD`. |
| `--url` | `DEVKIT_URL` | Dataverse environment URL. Not required for `FromPac`. |
| `--clientid` | `DEVKIT_CLIENT_ID` | Azure AD application client ID. |
| `--clientsecret` | `DEVKIT_CLIENT_SECRET` | Azure AD client secret. |
| `--pacprofile` | `DEVKIT_PAC_PROFILE` | PAC CLI profile name for `FromPac`. |
| `--username` | `DEVKIT_USERNAME` | Username for `OAuth` or `AD`. |
| `--password` | `DEVKIT_PASSWORD` | Password for `OAuth` or `AD`. |
| `--domain` | `DEVKIT_DOMAIN` | On-premises AD domain. |

Examples:

```powershell
devkit server --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile DEBUG

devkit server --auth ClientSecret --url https://org.crm.dynamics.com --clientid 00000000-0000-0000-0000-000000000000 --clientsecret "<secret>" --json DynamicsCrm.DevKit.Cli.json --profile DEBUG

devkit server --conn "AuthType=OAuth;Url=https://org.crm.dynamics.com;Username=user@contoso.com;Password=<password>;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=app://58145B91-0C36-4500-8554-080854F2AC97;LoginPrompt=Auto" --json DynamicsCrm.DevKit.Cli.json --profile DEBUG
```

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

The VSIX validates these combinations when a project is created.

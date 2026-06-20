DynamicsCrm.DevKit uses three solution-level configuration files. They live in the root folder of the Visual Studio solution or near the command execution folder, depending on the tool.

| File | Used by | Purpose |
|---|---|---|
| `DynamicsCrm.DevKit.json` | VSIX | Saved Dataverse connections for the Visual Studio extension. |
| `DynamicsCrm.DevKit.Cli.json` | CLI and VSIX-generated scripts | Deployment, generation, download, upload, modelbuilder, solution packager, and data source profiles. |
| `DynamicsCrm.DevKit.Config.json` | VSIX | Web resource file mappings and custom T4 template overrides. |

The matching wiki pages are:

* [DynamicsCrm.DevKit.json](DynamicsCrm.DevKit.json)
* [DynamicsCrm.DevKit.Cli.json](DynamicsCrm.DevKit.Cli.json)
* [DynamicsCrm.DevKit.Config.json](DynamicsCrm.DevKit.Config.json)

The CLI command surface itself is documented in [DynamicsCrm.DevKit.Cli](DynamicsCrm.DevKit.Cli).

## `DynamicsCrm.DevKit.json`

This file is created and updated by the VSIX connection dialog. It stores named Dataverse connections and the default selected connection.

Current schema:

```json
{
  "DefaultCrmConnection": "DEV",
  "CrmConnections": [
    {
      "Name": "DEV",
      "Type": "ClientSecret",
      "Url": "https://org.crm.dynamics.com",
      "ClientId": "00000000-0000-0000-0000-000000000000",
      "ClientSecret": "encrypted-secret",
      "CreatedAt": "2026-06-20T00:00:00Z",
      "ModifiedAt": "2026-06-20T00:00:00Z"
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

## Connection Fields

| Field | Description |
|---|---|
| `DefaultCrmConnection` | Name of the connection selected by default in the VSIX. |
| `CrmConnections` | List of saved connections. |
| `Name` | Unique display name in the VSIX saved-connection dropdown. |
| `Type` | `ClientSecret`, `Interactive`, `DeviceCode`, `FromPac`, `OAuth`, or `AD`. |
| `Url` | Dataverse or on-premises CRM URL. For `FromPac`, the URL is read from the PAC profile and saved for display. |
| `ClientId` | Azure AD application ID for `ClientSecret`; optional for `Interactive` and `DeviceCode`. |
| `ClientSecret` | Secret for `ClientSecret`. |
| `UserName` | Username for `OAuth` and `AD`. |
| `Password` | Password for `OAuth` and `AD`. |
| `TenantId` | Optional Azure AD tenant ID. |
| `PacProfile` | PAC CLI profile name for `FromPac`. |
| `LastTested`, `LastTestSuccess`, `LastTestError` | Optional connection test metadata. |
| `CreatedAt`, `ModifiedAt` | Optional connection tracking metadata. |

## Security Notes

The VSIX encrypts `Password` and `ClientSecret` before saving when the value is entered through the connection dialog. The encryption code is included in the project, so this is convenience encryption, not a secret vault.

Recommended practice:

* Do not commit real developer credentials.
* Prefer `ClientSecret` for service-principal automation.
* Prefer `FromPac`, `Interactive`, or `DeviceCode` for local development.
* Use CI/CD secret stores or environment variables for unattended CLI execution.

## Related Config Files

Use [DynamicsCrm.DevKit.Cli.json](DynamicsCrm.DevKit.Cli.json) for command profiles such as `servers`, `webresources`, `generators`, `modelbuilders`, and `solutionpackagers`.

Use [DynamicsCrm.DevKit.Config.json](DynamicsCrm.DevKit.Config.json) for VSIX web resource mappings and custom T4 template overrides.

Use [DynamicsCrm.DevKit.Cli](DynamicsCrm.DevKit.Cli) for command syntax, auth priority, and compatibility behavior.

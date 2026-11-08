## Purpose

`devkit server` deploys server-side assemblies (plugins, custom workflow
activities, custom actions/APIs, data providers) and creates virtual table
data source records. The task type is selected with `--type`; when omitted it
defaults to `servers`.

## Syntax

```powershell
devkit server --conn "YourConnectionString" --json "DynamicsCrm.DevKit.Cli.json" --profile "ProfileName"

# explicit task type
devkit server --type datasources --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## Options

Every command inherits the shared connection options (`--conn`, `--auth`,
`--url`, `--clientid`, `--clientsecret`, `--pacprofile`, `--username`,
`--password`, `--domain`, `--sdk-login`, `--json`, `--profile`) — see
[CLI-Commands](CLI-Commands) for the full list and the project `.env`
fallback (`DEVKIT_*` keys, CLI args win per field).

| Option | Description | Example |
|---|---|---|
| `--type` | Task type: `servers` (default), `plugins`, `workflows`, `dataproviders`, `datasources`. `datasource` is accepted as a shorthand for `datasources`. | `--type datasources` |
| `--onlyupdateassembly`, `--only-assembly` | Only update the assembly without registering steps. | `--only-assembly` |

## JSON Configuration

### `servers` section (types `servers`, `plugins`, `workflows`, `dataproviders`)

```json
{
  "servers": [
    {
      "profile": "DEBUG",
      "solution": "YourSolution",
      "folder": "bin\\Debug",
      "includefiles": [ "*.dll", "*.nupkg" ],
      "excludefiles": [ "*.pdb", "Microsoft.*.dll" ]
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Target solution unique name |
| `folder` | string | Yes | Folder containing the assemblies (relative to the current directory) |
| `includefiles` | array | Yes | File patterns to include (`.dll`, `.nupkg`) |
| `excludefiles` | array | Yes | File patterns to exclude |

### `datasources` section (`--type datasources`)

```json
{
  "datasources": [
    {
      "profile": "DEFAULT",
      "displayname": "My Data Source",
      "pluralname": "My Data Sources",
      "solution": "YourSolution"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `displayname` | string | Yes | Data source display name |
| `pluralname` | string | Yes | Data source plural display name |
| `solution` | string | Yes | Target solution unique name |

## Behavior

### Assembly deployment (`servers`, `plugins`, `workflows`, `dataproviders`)

- Detects registration metadata from `[CrmPluginRegistration]` attributes
- Registers/updates plugin steps, images, and secure configurations
- Handles plugin isolation modes (Sandbox/None)
- Only updates changed assemblies; preserves existing registrations
- Manages plugin step states (Active/Inactive)
- Supports `.dll` files and `.nupkg` plugin packages

### Data sources (`datasources`)

- Creates the virtual table data source entity records from the profile
- Validates the target solution exists

## Examples

### Example 1: Deploy the debug build

```powershell
devkit server --conn "AuthType=ClientSecret;Url=https://contoso.crm.dynamics.com;ClientId=APP_ID;ClientSecret=SECRET" --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"
```

### Example 2: Modern auth instead of a connection string

```powershell
devkit server --auth ClientSecret --url https://contoso.crm.dynamics.com --clientid APP_ID --clientsecret SECRET --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"
```

### Example 3: Only update the assembly (fast deploy)

```powershell
devkit server --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG" --only-assembly
```

### Example 4: Create data source records

```powershell
devkit server --type datasources --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## Related Pages

- [cli-plugin-deprecated](cli-plugin-deprecated) — deprecated `devkit plugin` alias
- [cli-workflow-deprecated](cli-workflow-deprecated) — deprecated `devkit workflow` alias
- [cli-dataprovider-deprecated](cli-dataprovider-deprecated) — deprecated `devkit dataprovider` alias
- [cli-datasource-deprecated](cli-datasource-deprecated) — deprecated `devkit datasource` alias
- [Connection](Connection) — connection strings and auth types

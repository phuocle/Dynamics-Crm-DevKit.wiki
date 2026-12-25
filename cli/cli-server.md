## Purpose

`devkit server` deploys server-side assemblies (plugins, custom workflow
activities, custom actions/APIs, data providers), creates virtual table data
source records (`--type datasources`), safely unregisters server components
(`--type unregister`), and manages plugin managed identities
(`--type managedidentity`). The task type is selected with `--type`; when
omitted it defaults to `servers`.

## Syntax

```powershell
devkit server --conn "YourConnectionString" --json "DynamicsCrm.DevKit.Cli.json" --profile "ProfileName"

# explicit task type
devkit server --type datasources --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# standalone unregister (no --json/--profile required)
devkit server --type unregister --target-type step --id "<step-guid>" --dry-run

# standalone managed identity lifecycle (no --json/--profile required)
devkit server --type managedidentity --action list
```

## Options

Every command inherits the shared connection options (`--conn`, `--auth`,
`--url`, `--clientid`, `--clientsecret`, `--accesstoken`, `--tenantid`,
`--certthumbprint`, `--certpath`, `--certpassword`, `--certstore`,
`--pacprofile`, `--username`, `--password`, `--domain`, `--json`, `--profile`) —
see [CLI-Commands](CLI-Commands) for the full list and the project `.env`
fallback (`DEVKIT_*` keys, CLI args win per field).

| Option | Description | Example |
|---|---|---|
| `--type`, `-t` | Task type: `servers` (default), `plugins`, `workflows`, `dataproviders`, `datasources` (alias `datasource`), `unregister`, `managedidentity` (aliases `managed-identity`, `mi`). | `--type managedidentity` |
| `--onlyupdateassembly`, `--only-assembly`, `-o` | Only update the assembly without registering steps. | `--only-assembly` |
| `--action` | Action for `--type managedidentity`: `list`, `detail`, `create`, `update`, `bind`, `unbind`, `delete`. | `--action create` |
| `--target-type` | Target component type: `image`, `step`, `assembly`, `package` (for `unregister`) or `assembly`, `package` (for `managedidentity` `bind`/`unbind`). | `--target-type step` |
| `--id` | Record GUID for `unregister` target or `managedidentity` record. | `--id "<guid>"` |
| `--target-id` | Target `pluginassembly` or `pluginpackage` GUID for `managedidentity` `bind`/`unbind`. | `--target-id "<guid>"` |
| `--identity-tenant-id` | Entra tenant GUID for `managedidentity` operations (does not alter CLI auth `--tenantid`). | `--identity-tenant-id "<guid>"` |
| `--expected-tenant-id` | Expected environment tenant GUID used to validate `managedidentity` tenant. | `--expected-tenant-id "<guid>"` |
| `--application-id` | Entra application GUID for `managedidentity` operations. | `--application-id "<guid>"` |
| `--name` | Display name or filter for `managedidentity` operations. | `--name "Contoso Plugin MI"` |
| `--solution` | Optional solution unique name for `managedidentity` `create`/`bind`. | `--solution "MySolution"` |
| `--dry-run` | Preview planned `unregister` or `managedidentity` changes without writing or deleting. | `--dry-run` |
| `--yes`, `-y` | Skip interactive confirmation prompts for `unregister` or `managedidentity` operations. | `--yes` |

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
- Supports `Unregister = true` on `[CrmPluginRegistration(...)]` to unregister or rename an existing plugin type/step on deploy without Plugin Registration Tool (PRT)
- Registers/updates plugin steps, images, and secure configurations
- Supports all 10 virtual table data provider events (`Retrieve`, `RetrieveMultiple`, `Create`, `Update`, `Delete`, `CreateMultiple`, `UpdateMultiple`, `DeleteMultiple`, `Upsert`, `UpsertMultiple`)
- Handles plugin isolation modes (Sandbox/None)
- Only updates changed assemblies; preserves existing registrations
- Manages plugin step states (Active/Inactive)
- Supports `.dll` files and `.nupkg` plugin packages

### Data sources (`datasources`)

- Creates the virtual table data source entity records from the profile
- Validates the target solution exists

### Unregister (`unregister`)

- Standalone mode (does not require `--json` or `--profile`)
- Safely removes plugin images, steps, assemblies, or plugin packages by `--target-type` and `--id`
- Supports `--dry-run` preview and `--yes` for non-interactive scripts

### Managed Identity (`managedidentity`)

- Standalone mode (does not require `--json` or `--profile`)
- Manages Dataverse `managedidentity` records (`list`, `detail`, `create`, `update`, `delete`) and binds/unbinds them to `pluginassembly` or `pluginpackage` records (`bind`, `unbind`)
- Validates Entra tenant alignment when `--expected-tenant-id` is supplied and supports `--dry-run` preview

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

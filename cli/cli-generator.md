## Purpose

The `generator` command generates client code from Dynamics 365 / Dataverse
metadata: C# late-bound entity classes, JavaScript/TypeScript form
declarations, and JavaScript/TypeScript Web API client code. The generator
type comes from the `type` property of the JSON profile — there is no `--type`
command option.

## Syntax

```powershell
devkit generator --conn "YourConnectionString" --json "DynamicsCrm.DevKit.Cli.json" --profile "ProfileName"

# modern auth instead of a connection string
devkit generator --auth ClientSecret --url https://contoso.crm.dynamics.com --clientid APP_ID --clientsecret SECRET --json "DynamicsCrm.DevKit.Cli.json" --profile "ACCOUNT"
```

## Options

Every command inherits the shared connection options (`--conn`, `--auth`,
`--url`, `--clientid`, `--clientsecret`, `--pacprofile`, `--username`,
`--password`, `--domain`, `--sdk-login`, `--json`, `--profile`) — see
[CLI-Commands](CLI-Commands) for the full list and the project `.env`
fallback (`DEVKIT_*` keys, CLI args win per field).

## JSON Configuration

Add a `generators` section in your `DynamicsCrm.DevKit.Cli.json`:

```json
{
  "generators": [
    {
      "profile": "ACCOUNT",
      "type": "CSharp",
      "rootfolder": "Dev.DevKit.Shared\\Entities",
      "rootnamespace": "Dev.DevKit.Shared.Entities",
      "entities": "account,contact"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `type` | string | Yes | Generator type: `CSharp`, `JsForm`, `TsForm`, `JsWebApi`, or `TsWebApi` |
| `rootfolder` | string | Yes | Output folder path (relative to the current directory) |
| `rootnamespace` | string | Yes* | Root namespace for generated code (* not used by `TsForm`/`TsWebApi`) |
| `entities` | string | Yes | Entity filter (see below) |
| `namespace` | string | No | Explicit namespace override (CSharp late-bound) |
| `debug` / `version` | string | No | Internal generation controls |

## Generator Types

| Type | Output files |
|---|---|
| `CSharp` | `{Entity}.generated.cs` — late-bound entity classes |
| `JsForm` | `{Entity}.js` (default shell), `{Entity}.form.js`, `{Entity}.d.ts` |
| `TsForm` | `{Entity}.form.ts` — TypeScript form declarations |
| `JsWebApi` | `{Entity}.webapi.js` (with `.d.ts` companion) |
| `TsWebApi` | `{Entity}.webapi.ts` — TypeScript Web API client |

## Entity Filter Options

### All entities — `"*"` or `"all"`

```json
"entities": "*"
```

Generates for every entity in the system (reads the full metadata cache —
slow on large organizations).

### Folder-based — `"folder"`, empty, or null

```json
"entities": "folder"
```

Only regenerates entities that already have a matching output file in
`rootfolder` (e.g. `*.generated.cs` for `CSharp`, `*.form.js` for `JsForm`).

### Specific entities — comma-separated list

```json
"entities": "account,contact,lead"
```

Generates only for the listed schema names.

## Examples

### Example 1: C# late-bound classes for specific entities

```powershell
devkit generator --conn "AuthType=ClientSecret;Url=https://contoso.crm.dynamics.com;ClientId=APP_ID;ClientSecret=SECRET" --json "DynamicsCrm.DevKit.Cli.json" --profile "CSHARP"
```

```json
{
  "generators": [
    {
      "profile": "CSHARP",
      "type": "CSharp",
      "rootfolder": "Entities",
      "rootnamespace": "MyProject.Entities",
      "entities": "account,contact,lead"
    }
  ]
}
```

### Example 2: TypeScript form declarations for all entities

```json
{
  "generators": [
    {
      "profile": "FORMS",
      "type": "TsForm",
      "rootfolder": "WebResources\\forms",
      "entities": "*"
    }
  ]
}
```

### Example 3: Update existing Web API files only

```json
{
  "generators": [
    {
      "profile": "WEBAPI",
      "type": "JsWebApi",
      "rootfolder": "WebResources\\webapi",
      "rootnamespace": "MyProject",
      "entities": "folder"
    }
  ]
}
```

## Output

Per-entity actions printed by the task:

- **CREATED** — new files created
- **UPDATED** — existing files updated
- **DO_NOTHING** — no changes needed (or no forms exist for the entity)
- **ERROR** — entity schema name not found

## Common Issues

| Issue | Solution |
|---|---|
| Entity not found | Verify the entity schema name exists in your environment |
| Files not updating | Check the `entities` filter and `rootfolder` path |
| TypeScript IntelliSense broken | Ensure the `.d.ts` companion files exist in the same folder |

## Performance Tips

1. Use specific entity lists instead of `"*"` for faster generation
2. Use `"folder"` to only update existing files
3. Separate profiles for different entity groups

## Related Pages

- [cli-modelbuilder](cli-modelbuilder) — early-bound classes via PAC ModelBuilder
- [Connection](Connection) — connection strings and auth types

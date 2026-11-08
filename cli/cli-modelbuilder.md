## Purpose

`devkit modelbuilder` generates early-bound entity classes by invoking PAC
CLI's `pac modelbuilder build` under the hood.

## Syntax

```powershell
devkit modelbuilder --conn "YourConnectionString" --json "DynamicsCrm.DevKit.Cli.json" --profile "ProfileName"

# modern auth instead of a connection string
devkit modelbuilder --auth ClientSecret --url https://contoso.crm.dynamics.com --clientid APP_ID --clientsecret SECRET --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## Options

Every command inherits the shared connection options (`--conn`, `--auth`,
`--url`, `--clientid`, `--clientsecret`, `--pacprofile`, `--username`,
`--password`, `--domain`, `--sdk-login`, `--json`, `--profile`) — see
[CLI-Commands](CLI-Commands) for the full list and the project `.env`
fallback (`DEVKIT_*` keys, CLI args win per field).

## JSON Configuration

Add a `modelbuilders` section in your `DynamicsCrm.DevKit.Cli.json`:

```json
{
  "modelbuilders": [
    {
      "profile": "DEFAULT",
      "namespace": "Dev.DevKit.ProxyTypes",
      "output": "Dev.DevKit.ProxyTypes\\ProxyTypes.cs",
      "entities": "*"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `namespace` | string | Yes | Namespace for generated classes |
| `output` | string | Yes | Output file path (relative to the current directory) |
| `entities` | string | No | Entity filter: `*` or `all` (everything) or a comma-separated list |

## What the Task Runs

The task builds and executes one `pac modelbuilder build` call with:

| Argument | Source |
|---|---|
| `/nologo`, `/suppressGeneratedCodeAttribute`, `/emitFieldsClasses` | always |
| `/generateGlobalOptionSets` | always |
| `/out:{output}` | `output` |
| `/namespace:{namespace}` | `namespace` |
| `/entitynamesfilter:{entities}` | `entities` (comma list becomes `;`-separated) — omitted for `*`/`all` |

## Behavior

- Generates a single `.cs` file containing entity classes, option set
  enumerations, relationship properties, and action request/response classes
- Version-controls well: the generated file is deterministic per metadata
- Don't edit generated code — extend with `partial` classes in separate files

## Examples

### Example 1: All entities

```json
{
  "modelbuilders": [
    {
      "profile": "DEFAULT",
      "namespace": "MyProject.ProxyTypes",
      "output": "Shared\\ProxyTypes.cs",
      "entities": "*"
    }
  ]
}
```

```powershell
devkit modelbuilder --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

### Example 2: Selected entities

```json
{
  "modelbuilders": [
    {
      "profile": "MINIMAL",
      "namespace": "MyProject.Entities",
      "output": "Entities\\EarlyBound.cs",
      "entities": "account,contact,lead"
    }
  ]
}
```

## Related Pages

- [cli-generator](cli-generator) — late-bound classes and form/webapi code
- [cli-proxytype-deprecated](cli-proxytype-deprecated) — deprecated `devkit proxytype` alias
- [Connection](Connection) — connection strings and auth types

## Purpose

`devkit pcf` builds, packages, deploys, or safely removes Power Apps Component Framework (PCF) custom controls. It separates local build/package steps from Dataverse deployment, supports `--dry-run` previews, and enforces managed-component and dependency checks before removal.

## Syntax

```powershell
devkit pcf <action> [options]

# build a PCF project locally
devkit pcf build --project ./MyControl --configuration Release

# package into a Dataverse solution
devkit pcf package --project ./MyControl --solution ./MySolution --configuration Release

# deploy via solution import (or --push-dev for pac pcf push)
devkit pcf deploy --project ./MyControl --solution ./MySolution --dry-run

# safely remove a custom control (requires Dataverse connection)
devkit pcf remove --control Contoso.MyControl --dry-run
```

## Actions

| Action | Dataverse connection required | Description |
|---|:---:|---|
| `build` | No | Builds the PCF project (`ControlManifest.Input.xml` and `package.json`) with the selected configuration. |
| `package` | No | Packages the PCF control into a Dataverse solution (`.zip`). |
| `deploy` | Via PAC / `--environment` | Imports the packaged solution into Dataverse, or runs `pac pcf push` when `--push-dev` is specified. |
| `remove` | Yes | Checks managed status and blocking dependencies before removing a custom control from Dataverse. |

## Options

For `remove`, `devkit pcf` inherits the shared connection options (`--conn`, `--auth`, `--url`, etc.) and project `.env` fallback (`DEVKIT_*`) — see [CLI-Commands](CLI-Commands).

| Option | Description | Default |
|---|---|---|
| `[action]`, `-a`, `--action` | PCF action: `build`, `package`, `deploy`, or `remove`. | - |
| `-p`, `--project` | Path to the PCF project directory (containing `ControlManifest.Input.xml` and `package.json`). Required for `build`, `package`, `deploy`. | - |
| `-c`, `--configuration` | Build configuration: `Debug` or `Release`. | `Release` |
| `-o`, `--out` | Output or solution staging directory. | - |
| `-s`, `--solution` | Solution project directory (or `.zip` path for `deploy`). | - |
| `--package-type` | Solution package type: `Unmanaged`, `Managed`, or `Both`. | `Unmanaged` |
| `--environment` | Target Dataverse environment URL or ID for `pac solution import`. | - |
| `--push-dev` | Explicitly use `pac pcf push` for dev deployment instead of solution import. | `false` |
| `--publisher-prefix` | Publisher prefix for `--push-dev` (defaults to manifest namespace). | - |
| `--control` | Custom control name or GUID (required for `remove`). | - |
| `--dry-run` | Preview planned commands or dependency checks without executing mutating processes or writes. | `false` |

## Examples

### Build a PCF control in Release mode

```powershell
devkit pcf build --project ./MyControl --configuration Release
```

### Package a PCF control into a solution

```powershell
devkit pcf package --project ./MyControl --solution ./MySolution --package-type Unmanaged
```

### Preview a deployment with `--dry-run`

```powershell
devkit pcf deploy --project ./MyControl --solution ./MySolution --dry-run
```

### Check dependencies before removing a custom control

```powershell
devkit pcf remove --control Contoso.MyControl --dry-run
```

## Related Pages

- [CLI-Commands](CLI-Commands) — full `devkit` CLI command catalog
- [Connection](Connection) — authentication types and project `.env` configuration
- [mcp_inspect_metadata](mcp_inspect_metadata) — discover installed PCF controls (`resource='custom_controls'`)
- [mcp_manage_ui](mcp_manage_ui) — bind or unbind PCF controls on forms and grids

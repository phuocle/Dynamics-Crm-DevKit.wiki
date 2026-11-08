## Purpose

`devkit solution` extracts or packs Dataverse solutions using PAC CLI
(`TaskPacSolutionPackager`). It replaces the deprecated `devkit legacy-solution`.

## Syntax

```powershell
devkit solution --json "DynamicsCrm.DevKit.Cli.json" --profile "RELEASE"
```

No connection arguments are needed for `Pack`; `Extract` connects to
Dataverse to export the solution first, so it accepts the shared connection
options (`--conn`, `--auth`, `--url`, ... — see [CLI-Commands](CLI-Commands)
and the project `.env` fallback).

## JSON Configuration

Uses the `solutionpackagers` section in `DynamicsCrm.DevKit.Cli.json`:

```json
{
  "solutionpackagers": [
    {
      "profile": "RELEASE",
      "solution": "MySolution",
      "folder": "Solution",
      "type": "Extract",
      "solutiontype": "Unmanaged",
      "mapfile": "map.xml"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Solution unique name (export source for `Extract`) |
| `folder` | string | Yes | Working folder (relative to the current directory) |
| `type` | string | Yes | `Extract` or `Pack` |
| `solutiontype` | string | Yes | `Managed`, `Unmanaged`, or `Both` |
| `mapfile` | string | No | Solution packager map XML file path |
| `rootfolder` | string | No | Root folder inside the extracted tree |

Behavior notes:

- `Pack` requires `<folder>\<solutiontype>\Other\Solution.xml` to exist
- `Extract` exports the solution from Dataverse into
  `<folder>\Solutions-Extract\` (managed/unmanaged per `solutiontype`) before
  unpacking
- The legacy `--version` parameter is no longer needed — PAC CLI is used
  instead of SolutionPackager.exe

## Related Pages

- [cli-legacy-solution-deprecated](cli-legacy-solution-deprecated) — deprecated `devkit legacy-solution` alias
- [Connection](Connection) — connection strings and auth types

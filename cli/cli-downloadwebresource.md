## Purpose

> **DEPRECATED** — `devkit downloadwebresource` now auto-redirects to
> [`devkit webresource --type download`](cli-webresource). Existing scripts and
> the generated `download.webresources.bat`/`.sh` keep working; update them to
> the new form when convenient. The `downloadwebresources` JSON section is
> unchanged.

`devkit downloadwebresource` downloads web resources from a Dataverse solution.

## Syntax

```powershell
devkit downloadwebresource --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# preferred equivalent
devkit webresource --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `downloadwebresources` section in `DynamicsCrm.DevKit.Cli.json`.

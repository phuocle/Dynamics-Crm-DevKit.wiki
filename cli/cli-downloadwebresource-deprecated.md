## Status

> **DEPRECATED** — `devkit downloadwebresource` auto-redirects to
> [`devkit webresource --type download`](cli-webresource). Existing scripts and
> the generated `download.webresources.bat`/`.sh` keep working; update them to
> the new form when convenient. The `downloadwebresources` JSON section is
> unchanged.

## Behavior

Downloads the web resources of a Dataverse solution to a local folder — the
same flow as `devkit webresource --type download` (`TaskDownloadWebResource`).

## Syntax

```powershell
# deprecated
devkit downloadwebresource --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# preferred equivalent
devkit webresource --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `downloadwebresources` section in `DynamicsCrm.DevKit.Cli.json` —
see [cli-webresource](cli-webresource) for the section properties.

## Related Pages

- [cli-webresource](cli-webresource) — the current web resource command

## Status

> **DEPRECATED** — `devkit downloadreport` auto-redirects to
> [`devkit report --type download`](cli-report). Existing scripts and the
> generated `download.reports.bat`/`.sh` keep working; update them to the new
> form when convenient. The `downloadreports` JSON section is unchanged.

## Behavior

Downloads the reports of a Dataverse solution to a local folder — the same
flow as `devkit report --type download` (`TaskDownloadReport`).

## Syntax

```powershell
# deprecated
devkit downloadreport --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# preferred equivalent
devkit report --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `downloadreports` section in `DynamicsCrm.DevKit.Cli.json` — see
[cli-report](cli-report) for the section properties.

## Related Pages

- [cli-report](cli-report) — the current report command

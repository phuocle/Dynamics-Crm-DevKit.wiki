## Status

> **DEPRECATED** — `devkit uploadreport` auto-redirects to
> [`devkit report --type upload`](cli-report). Existing scripts and the
> generated `upload.reports.bat`/`.sh` keep working; update them to the new
> form when convenient. The `uploadreports` JSON section is unchanged.

## Behavior

Uploads the `.rdl` files of a Dataverse solution — the same flow as
`devkit report --type upload` (`TaskUploadReport`). It also keeps the fast
deploy overrides: `--file` (single `.rdl` without a profile), `--report` and
`--language`.

## Syntax

```powershell
# deprecated
devkit uploadreport --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# preferred equivalent
devkit report --type upload --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `uploadreports` section in `DynamicsCrm.DevKit.Cli.json` — see
[cli-report](cli-report) for the section properties.

## Related Pages

- [cli-report](cli-report) — the current report command

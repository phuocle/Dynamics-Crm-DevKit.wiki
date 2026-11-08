## Status

> **DEPRECATED** — `devkit datasource` auto-redirects to
> [`devkit server --type datasources`](cli-server) (`--type datasource` is
> accepted as a shorthand). Existing scripts and the generated
> `deploy.datasource.bat`/`.sh` keep working; update them to the new form when
> convenient. The `datasources` JSON section is unchanged.

## Behavior

Creates virtual table data source records from configuration — the same flow
as `devkit server --type datasources` (`TaskDataSource`).

## Syntax

```powershell
# deprecated
devkit datasource --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# preferred equivalent
devkit server --type datasources --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `datasources` section in `DynamicsCrm.DevKit.Cli.json` — see
[cli-server](cli-server) for the section properties.

## Related Pages

- [cli-server](cli-server) — the current server command (datasources type)

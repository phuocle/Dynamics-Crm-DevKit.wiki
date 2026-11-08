## Status

> **DEPRECATED** — `devkit workflow` is a compatibility alias of
> [`devkit server`](cli-server) with the default server type `workflows`
> (`ServerCommand.WorkflowCommand`). It still works, but update scripts and CI
> to use `devkit server` directly.

## Behavior

`devkit workflow` runs the same server deployment flow as `devkit server` with
the server type defaulted to `workflows` (still overridable with `--type`). It
reads the `servers` section of `DynamicsCrm.DevKit.Cli.json` and deploys custom
workflow activity assemblies.

## Syntax

```powershell
# deprecated
devkit workflow --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"

# current equivalent
devkit server --type workflows --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"
```

## JSON Section

Uses the `servers` section in `DynamicsCrm.DevKit.Cli.json` — see
[cli-server](cli-server) for the section properties.

## Related Pages

- [cli-server](cli-server) — the current server deployment command

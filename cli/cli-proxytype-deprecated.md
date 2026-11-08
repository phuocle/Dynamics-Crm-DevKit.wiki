## Status

> **DEPRECATED** — `devkit proxytype` auto-redirects to
> [`devkit modelbuilder`](cli-modelbuilder). It still works, but update
> scripts and CI to use `devkit modelbuilder` directly. In
> `DynamicsCrm.DevKit.Cli.json` you can rename the `proxytypes` section to
> `modelbuilders`.

## Behavior

`devkit proxytype` reads the legacy `proxytypes` section of
`DynamicsCrm.DevKit.Cli.json`, converts each profile to a `modelbuilders`
profile (`namespace`, `output`, `entities` carry over), and runs the
ModelBuilder task (`pac modelbuilder build`).

## Syntax

```powershell
# deprecated
devkit proxytype --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"

# current equivalent
devkit modelbuilder --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEFAULT"
```

## JSON Section

Uses the `proxytypes` section (same shape as `modelbuilders`:
`profile`, `namespace`, `output`, `entities`).

## Related Pages

- [cli-modelbuilder](cli-modelbuilder) — the current early-bound generator

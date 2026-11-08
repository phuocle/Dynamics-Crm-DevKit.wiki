## Status

> **DEPRECATED** — `devkit legacy-solution` auto-redirects to
> [`devkit solution`](cli-solution). It still works, but update scripts and CI
> to use `devkit solution` directly.

## Behavior

`devkit legacy-solution` reads the legacy `solutionpackagers` section of
`DynamicsCrm.DevKit.Cli.json` and runs the PAC solution packager flow used by
`devkit solution`. The old SolutionPackager.exe `--version` parameter is no
longer needed.

## Syntax

```powershell
# deprecated
devkit legacy-solution --json "DynamicsCrm.DevKit.Cli.json" --profile "RELEASE"

# current equivalent
devkit solution --json "DynamicsCrm.DevKit.Cli.json" --profile "RELEASE"
```

## JSON Section

Uses the `solutionpackagers` section in `DynamicsCrm.DevKit.Cli.json` — see
[cli-solution](cli-solution) for the section properties.

## Related Pages

- [cli-solution](cli-solution) — the current PAC solution packager command

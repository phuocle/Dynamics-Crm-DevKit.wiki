Modern .NET console project for Dataverse automation.

## Visual Studio Display Name

`03. Console Core Project`

## Purpose

Use this template for cross-platform Dataverse automation tools, migration utilities, diagnostics, or administrative scripts that should run on modern .NET.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```03. Console Core Project```

## Project convention name

```[SolutionName].ConsoleCore[.Name?]```

```
ABC -> ABC.ConsoleCore
ABC -> ABC.ConsoleCore.BatchJobs (entered project name: BatchJobs)
ABC.DEF -> ABC.DEF.ConsoleCore
```

## Generated Files

| File | Purpose |
|---|---|
| `Program.cs` | Console entry point. |
| `App.cs` | Main application logic. |
| `AppSettings.json` | Configuration file for connection settings. |
| `Lib/Helper.cs` | Dataverse helper methods. |
| `Lib/TracingServiceFake.cs` | Simple tracing service for local debugging. |
| `README.md` | Project-local notes. |

## Technology

- .NET 10.0.
- `Microsoft.PowerPlatform.Dataverse.Client`.
- `Microsoft.Extensions.Configuration` with `AppSettings.json`.
- NSubstitute.
- DynamicsCrm.DevKit analyzers.
- Imports the solution's Shared project.

## Notes

- The .NET Core console project does **not** support the `AD` connection type (on-premises AD authentication requires WCF, which is not fully supported on modern .NET). Use the [Console Project Template](Console-Project-Template) for `AD` connections.
- This is the project to use for `DeviceCode` and `FromPac` connection types.

## When To Use

- Build Dataverse command-line utilities.
- Run repeatable data maintenance tasks.
- Prototype SDK logic before moving it into plugins or workflows.

## Related

- [Console Project Template](Console-Project-Template)
- [Shared Project Template](Shared-Project-Template)
- [Connection](Connection)
- [Configuration](Configuration)

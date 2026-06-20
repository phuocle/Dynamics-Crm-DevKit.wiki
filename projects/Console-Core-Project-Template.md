Modern .NET console project for Dataverse automation.

## Visual Studio Display Name

`03. Console Core Project`

## Purpose

Use this template for cross-platform Dataverse automation tools, migration utilities, diagnostics, or administrative scripts that should run on modern .NET.

## Generated Files

| File | Purpose |
|---|---|
| `Program.cs` | Console entry point. |
| `App.cs` | Main application logic. |
| `Helper.cs` | Dataverse helper methods. |
| `TracingServiceFake.cs` | Simple tracing service for local debugging. |
| `AppSettings.json` | Configuration file for connection settings. |

## Technology

- .NET 10.0.
- `Microsoft.PowerPlatform.Dataverse.Client`.
- `Microsoft.Extensions.Configuration`.
- DynamicsCrm.DevKit analyzers.

## When To Use

- Build Dataverse command-line utilities.
- Run repeatable data maintenance tasks.
- Prototype SDK logic before moving it into plugins or workflows.

## Related

- [Connection](Connection)
- [Configuration](Configuration)

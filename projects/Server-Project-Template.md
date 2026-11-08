Server-side Dataverse project for plugins, workflows, custom actions, custom APIs, and data providers.

## Visual Studio Display Name

`04. Server Project`

## Purpose

Use this template for server-side Dataverse assemblies. It creates a .NET Framework project with strong-name signing, deployment batch files, DevKit analyzer support, and references for Dataverse server extensions.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```04. Server Project```

## Project convention name

```[SolutionName].Server[.Name?]```

```
ABC -> ABC.Server
ABC -> ABC.Server.Plugins (entered project name: Plugins)
ABC.DEF -> ABC.DEF.Server
```

## Generated Files

| File | Purpose |
|---|---|
| `key.snk` | Strong-name key used to sign the server assembly. |
| `deploy.debug.bat` + `deploy.debug.sh` | Build and deploy server-side components. |
| `deploy.debug.only.bat` + `deploy.debug.only.sh` | Deploy without rebuilding. |
| `README.md` | Project-local notes generated from the template. |

## Technology

- .NET Framework 4.6.2.
- `Microsoft.CrmSdk.CoreAssemblies` and `Microsoft.CrmSdk.Workflow`.
- DynamicsCrm.DevKit analyzers.
- Imports the solution's Shared project.

## When To Use

- Build Dataverse plugins.
- Build custom workflow activities.
- Build custom actions or custom API handlers.
- Build virtual table data provider operation classes.

## Requirements

- A Shared Project for generated entities and common code.
- DynamicsCrm.DevKit CLI deployment configuration.

## Related

- [Shared Project Template](Shared-Project-Template)
- [Package Project Template](Package-Project-Template)
- [C# Plugin Item Template](CSharp-Plugin-Item-Template)
- [C# Workflow Item Template](CSharp-Workflow-Item-Template)
- [C# Custom Api Item Template](CSharp-Custom-Api-Item-Template)
- [CLI server command](cli-server)

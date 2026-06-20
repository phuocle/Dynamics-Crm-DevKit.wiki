Server-side Dataverse project for plugins, workflows, custom actions, custom APIs, and data providers.

## Visual Studio Display Name

`04. Server Project`

## Purpose

Use this template for server-side Dataverse assemblies. It creates a .NET Framework project with strong-name signing, deployment batch files, DevKit analyzer support, and references for Dataverse server extensions.

## Generated Files

| File | Purpose |
|---|---|
| `key.snk` | Strong-name key used to sign the server assembly. |
| `deploy.debug.bat` | Builds and deploys server-side components. |
| `deploy.debug.only.bat` | Deploys without rebuilding. |
| `README.md` | Project-local notes generated from the template. |

## When To Use

- Build Dataverse plugins.
- Build custom workflow activities.
- Build custom actions or custom API handlers.
- Build virtual table data provider operation classes.

## Requirements

- A Shared Project for generated entities and common code.
- DynamicsCrm.DevKit CLI deployment configuration.

## Related

- [C# Plugin Item Template](CSharp-Plugin-Item-Template)
- [C# Workflow Item Template](CSharp-Workflow-Item-Template)
- [C# Custom Api Item Template](CSharp-Custom-Api-Item-Template)
- [CLI server command](cli-server)

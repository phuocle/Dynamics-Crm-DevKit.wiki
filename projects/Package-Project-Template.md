Server-side Dataverse project for plugins that need NuGet package dependencies.

## Visual Studio Display Name

`05. Package Project`

## Purpose

Use this template when a plugin or server-side component needs external assemblies. The project is configured for dependent assembly packaging and DevKit deployment.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```05. Package Project```

## Project convention name

```[SolutionName].Package[.Name?]```

```
ABC -> ABC.Package
ABC -> ABC.Package.Json (entered project name: Json)
ABC.DEF -> ABC.DEF.Package
```

## Generated Files

| File | Purpose |
|---|---|
| `deploy.debug.bat` + `deploy.debug.sh` | Build, package dependencies, and deploy. |
| `deploy.debug.only.bat` + `deploy.debug.only.sh` | Deploy without rebuilding. |
| `README.md` | Project-local notes generated from the template. |

## Technology

- .NET Framework 4.6.2.
- `Microsoft.CrmSdk.CoreAssemblies` and `Microsoft.CrmSdk.Workflow`.
- DynamicsCrm.DevKit analyzers.
- Imports the solution's Shared project.

## When To Use

- A plugin needs third-party NuGet packages.
- You want a server assembly deployment flow that handles dependent assemblies.
- You need shared code plus external libraries in a Dataverse server-side project.

## Notes

- Add NuGet package references to the generated project.
- Keep dependencies compatible with Dataverse plugin runtime constraints.
- Use [Server Project Template](Server-Project-Template) when no dependent assemblies are required.

## Related

- [Shared Project Template](Shared-Project-Template)
- [C# Plugin Item Template](CSharp-Plugin-Item-Template)
- [CLI server command](cli-server)

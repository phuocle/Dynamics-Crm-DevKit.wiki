Server-side Dataverse project for plugins that need NuGet package dependencies.

## Visual Studio Display Name

`05. Package Project`

## Purpose

Use this template when a plugin or server-side component needs external assemblies. The project is configured for dependent assembly packaging and DevKit deployment.

## Generated Files

| File | Purpose |
|---|---|
| `deploy.debug.bat` | Builds, packages dependencies, and deploys. |
| `deploy.debug.only.bat` | Deploys without rebuilding. |
| `README.md` | Project-local notes generated from the template. |

## When To Use

- A plugin needs third-party NuGet packages.
- You want a server assembly deployment flow that handles dependent assemblies.
- You need shared code plus external libraries in a Dataverse server-side project.

## Notes

- Add NuGet package references to the generated project.
- Keep dependencies compatible with Dataverse plugin runtime constraints.
- Use [Server Project Template](Server-Project-Template) when no dependent assemblies are required.

## Related

- [C# Plugin Item Template](CSharp-Plugin-Item-Template)
- [CLI server command](cli-server)

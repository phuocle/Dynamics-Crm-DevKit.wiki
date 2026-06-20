### Description
JavaScript web resource project for Dataverse model-driven apps.

## Visual Studio Display Name

`06. WebResource Project`

## Purpose

Use this template for browser-side Dataverse development with plain JavaScript. It includes DevKit helper scripts, IntelliSense typings, form/Web API code generation scripts, and deployment scripts.

## Generated Structure

| File or folder | Purpose |
|---|---|
| `devkit.js` | DevKit JavaScript helper library for Dataverse form scripting. |
| `DevKit.d.ts` | TypeScript declaration file for IntelliSense. |
| `jsconfig.json` | JavaScript project IntelliSense configuration. |
| `package.json` | npm metadata and dependencies. |
| `generator.form.bat` | Runs form code generation. |
| `generator.webapi.bat` | Runs Web API code generation. |
| `deploy.debug.bat` | Deploys web resources to Dataverse. |
| `entities`, `js`, `html`, `css`, `images`, `resources` | Working folders for generated code and web resource files. |

## When To Use

- Build JavaScript form scripts and web resources.
- Generate JavaScript helpers from Dataverse metadata.
- Deploy web resources from Visual Studio projects through DevKit CLI.

## Requirements

- Node.js and npm.
- DynamicsCrm.DevKit CLI.
- A configured `DynamicsCrm.DevKit.Cli.json` profile.

## Related

- [WebResource TypeScript Project Template](WebResource-TypeScript-Project-Template)
- [CLI webresource command](cli-webresource)
- [CLI generator command](cli-generator)

### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```05. C# WebResource Project```

![Shared-Project-Template](images/projects/05.webresource.png)

### Project convention name

```[SolutionName].WebResource.[Name?].csproj```

### E.g.:
```
ABC.sln -> ACB.WebResource.csproj
ABC.sln -> ABC.WebResource.Base.csproj
ABC.DEF.sln -> ABC.DEF.WebResource.Module1.csproj
```

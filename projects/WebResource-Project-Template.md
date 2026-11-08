JavaScript web resource project for Dataverse model-driven apps.

## Visual Studio Display Name

`06. WebResource Project`

## Purpose

Use this template for browser-side Dataverse development with plain JavaScript. It includes DevKit helper scripts, IntelliSense typings, form/Web API code generation scripts, and deployment scripts.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```06. WebResource Project```

![WebResource Project Template](images/projects/05.webresource.png)

## Project convention name

```[SolutionName].WebResource[.Name?]```

```
ABC -> ABC.WebResource
ABC -> ABC.WebResource.Base (entered project name: Base)
ABC.DEF -> ABC.DEF.WebResource.Module1
```

## Generated Structure

| File or folder | Purpose |
|---|---|
| `devkit.js` | DevKit JavaScript helper library for Dataverse form scripting. |
| `DevKit.d.ts` | TypeScript declaration file for IntelliSense. |
| `jsconfig.json` | JavaScript project IntelliSense configuration. |
| `package.json` | npm metadata and dependencies. |
| `generator.form.bat` + `generator.form.sh` | Run form code generation. |
| `generator.webapi.bat` + `generator.webapi.sh` | Run Web API code generation. |
| `deploy.debug.bat` + `deploy.debug.sh` | Deploy web resources to Dataverse. |
| `README.md` | Project-local notes. |

The code generator creates an `entities` folder with generated per-entity scripts and typings when you run `generator.form.bat` / `generator.webapi.bat` or add [JavaScript Form](JavaScript-Form-Item-Template) / [JavaScript WebApi](JavaScript-WebApi-Item-Template) items.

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
- [JavaScript Form Item Template](JavaScript-Form-Item-Template)
- [JavaScript WebApi Item Template](JavaScript-WebApi-Item-Template)
- [CLI webresource command](cli-webresource)
- [CLI generator command](cli-generator)

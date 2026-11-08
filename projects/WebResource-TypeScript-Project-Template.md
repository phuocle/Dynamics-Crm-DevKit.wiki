Modern web resource project for Dataverse client scripting with TypeScript, esbuild, and DevKit deployment scripts.

## Visual Studio Display Name

`13. WebResource TypeScript Project`

## Purpose

Use this template when the web resource project should be written in TypeScript instead of plain JavaScript. It provides a typed Dataverse client scripting setup, a bundling pipeline, generated form/Web API typings, and deployment scripts.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```13. WebResource TypeScript Project```

## Project convention name

```[SolutionName].WebResourceTs[.Name?]```

```
ABC -> ABC.WebResourceTs
ABC -> ABC.WebResourceTs.Base (entered project name: Base)
ABC.DEF -> ABC.DEF.WebResourceTs.Module1
```

## Generated Structure

| File or folder | Purpose |
|---|---|
| `devkit.ts` | DevKit TypeScript helper library for Dataverse form scripting. |
| `devkitts.d.ts` | TypeScript declarations used by the project. |
| `build.js` | esbuild configuration for bundling and minification. |
| `tsconfig.json` | TypeScript compiler configuration. |
| `.eslintrc.json` | ESLint configuration. |
| `package.json` | npm scripts and build dependencies. |
| `generator.form.bat` + `generator.form.sh` | Run DevKit form code generation. |
| `generator.webapi.bat` + `generator.webapi.sh` | Run DevKit Web API code generation. |
| `deploy.debug.bat` + `deploy.debug.sh` | Deploy generated and built web resources to Dataverse. |
| `deploy.release.bat` + `deploy.release.sh` | Deploy the release build to Dataverse. |

The code generator creates an `entities` folder with generated per-entity typings and scripts when you run `generator.form.bat` / `generator.webapi.bat` or add [TypeScript Form](TypeScript-Form-Item-Template) / [TypeScript WebApi](TypeScript-WebApi-Item-Template) items.

## When To Use

- Build model-driven app form scripts in TypeScript.
- Bundle and minify web resources before deployment.
- Generate typed form and Web API helpers from Dataverse metadata.

## Requirements

- Node.js and npm.
- DynamicsCrm.DevKit CLI.
- A configured `DynamicsCrm.DevKit.Cli.json` profile for generation and deployment.

## Common Workflow

```powershell
npm install
npm run build
.\generator.form.bat
.\generator.webapi.bat
.\deploy.debug.bat
```

## Related

- [WebResource Project Template](WebResource-Project-Template)
- [TypeScript Form Item Template](TypeScript-Form-Item-Template)
- [TypeScript WebApi Item Template](TypeScript-WebApi-Item-Template)
- [CLI webresource command](cli-webresource)
- [CLI generator command](cli-generator)

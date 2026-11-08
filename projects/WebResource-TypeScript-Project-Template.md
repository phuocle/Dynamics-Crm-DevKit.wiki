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
| `tsconfig.json` | TypeScript compiler configuration. |
| `.eslintrc.json` | ESLint configuration. |
| `build.js` | esbuild configuration for bundling and minification. |
| `package.json` | npm scripts and build dependencies. |
| `deploy.debug.bat` | Deploys generated and built web resources to Dataverse. |
| `deploy.release.bat` | Deploys the release build to Dataverse. |
| `lib/devkit.ts` | DevKit TypeScript helper library for Dataverse form scripting. |
| `lib/devkit.d.ts` | TypeScript declarations used by the project. |
| `entities/generator.form.bat` | Runs DevKit form code generation into `entities/`. |
| `entities/generator.webapi.bat` | Runs DevKit Web API code generation into `entities/`. |
| `README.md` | Project-local notes. |

Running the generator scripts or adding [TypeScript Form](TypeScript-Form-Item-Template) / [TypeScript WebApi](TypeScript-WebApi-Item-Template) items creates per-entity typings and scripts under `entities/`. Adding files through the [DevKit files item](DevKit-File-Item-Template) places them under `bat/`.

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
.\entities\generator.form.bat
.\entities\generator.webapi.bat
.\deploy.debug.bat
```

## Related

- [WebResource Project Template](WebResource-Project-Template)
- [TypeScript Form Item Template](TypeScript-Form-Item-Template)
- [TypeScript WebApi Item Template](TypeScript-WebApi-Item-Template)
- [CLI webresource command](cli-webresource)
- [CLI generator command](cli-generator)

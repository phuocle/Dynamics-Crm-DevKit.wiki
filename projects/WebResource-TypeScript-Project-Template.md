Modern web resource project for Dataverse client scripting with TypeScript, esbuild, and DevKit deployment scripts.

## Visual Studio Display Name

`13. WebResource TypeScript Project`

## Purpose

Use this template when the web resource project should be written in TypeScript instead of plain JavaScript. It provides a typed Dataverse client scripting setup, a bundling pipeline, generated form/Web API typings, and deployment scripts.

## Generated Structure

| File or folder | Purpose |
|---|---|
| `devkit.ts` | DevKit TypeScript helper library for Dataverse form scripting. |
| `devkitts.d.ts` | TypeScript declarations used by the project. |
| `build.js` | esbuild configuration for bundling and minification. |
| `tsconfig.json` | TypeScript compiler configuration. |
| `package.json` | npm scripts and build dependencies. |
| `generator.form.bat` | Runs DevKit form code generation. |
| `generator.webapi.bat` | Runs DevKit Web API code generation. |
| `deploy.debug.bat` | Deploys generated and built web resources to Dataverse. |
| `entities`, `html`, `css`, `images`, `resources` | Working folders for generated typings and web resource files. |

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
- [CLI webresource command](cli-webresource)
- [CLI generator command](cli-generator)

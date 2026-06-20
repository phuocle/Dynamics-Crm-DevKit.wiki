# Tools

`devkit-tool` is the DynamicsCrm.DevKit companion .NET global tool for documentation generation, code documentation, coverage conversion, minification, password decryption, entity scaffolding, and solution layer inspection.

## Commands

| Command | Description | Documentation |
|---|---|---|
| `documentgenerator` | Generate Dataverse entity documentation as Markdown from live solution metadata. | [tools-documentgenerator](tools-documentgenerator) |
| `documentcodegenerator` | Generate server-side code documentation from compiled assemblies. | [tools-documentcodegenerator](tools-documentcodegenerator) |
| `coveragetoxml` | Convert Visual Studio `.coverage` files to XML. | [tools-coveragetoxml](tools-coveragetoxml) |
| `nuglify` | Minify HTML, CSS, or JavaScript files. | [tools-nuglify](tools-nuglify) |
| `decrypt` | Decrypt an encrypted password string. | [tools-decrypt](tools-decrypt) |
| `createentity` | Create a Dataverse entity with standard forms and attributes. | [tools-createentity](tools-createentity) |
| `solutionlayer` | Check unmanaged active solution layers in Dataverse solutions. | [tools-solutionlayer](tools-solutionlayer) |

## Install

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Tool
```

Update an existing installation:

```powershell
dotnet tool update --global DynamicsCrm.DevKit.Tool
```

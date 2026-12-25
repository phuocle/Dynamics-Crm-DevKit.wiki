`devkit tool` provides built-in DynamicsCrm.DevKit utility subcommands inside `DynamicsCrm.DevKit.Cli` for documentation generation, code documentation, coverage conversion, minification, and solution layer auditing.

> [!NOTE]
> The standalone `DynamicsCrm.DevKit.Tool` (`devkit-tool`) package has been retired. Use `devkit tool <subcommand>` from `DynamicsCrm.DevKit.Cli` instead.

## Subcommands

| Command | Description | Documentation |
|---|---|---|
| `devkit tool doc` | Generate Dataverse solution & entity Markdown docs from one or more solutions (`--solutions`, ERD, Global OptionSets, Apps, WebResources, PluginSteps, Automations, Env Vars, Security Roles, Custom APIs, Reports/Dashboards, Field Security, Connection Refs, and optional `--code-folders` one-command pipeline). | [tools-documentgenerator](tools-documentgenerator) |
| `devkit tool doc-code` | Generate server-side code documentation in Markdown from compiled assemblies (`[DocumentMethod]`). | [tools-documentcodegenerator](tools-documentcodegenerator) |
| `devkit tool coverage-to-xml` | Convert Visual Studio `.coverage` files to XML via `dotnet-coverage`. | [tools-coveragetoxml](tools-coveragetoxml) |
| `devkit tool nuglify` | Minify HTML, CSS, or JavaScript files using NUglify. | [tools-nuglify](tools-nuglify) |
| `devkit tool solution-layer` | Audit unmanaged active solution layers across one or more Dataverse solutions. | [tools-solutionlayer](tools-solutionlayer) |

## Install

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Cli
```

Update an existing installation:

```powershell
dotnet tool update --global DynamicsCrm.DevKit.Cli
```

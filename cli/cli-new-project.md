## Purpose

`devkit new-project` scaffolds one DevKit PROJECT template (Shared, Console,
Server, ...) and registers it in the required `--solution`. Split from the
old combined `devkit new` (removed) so the command owns exactly the arguments
its templates take. Project templates generate fully offline — no Dataverse
connection is required; some templates offer an optional (skippable)
connection prompt to bake the connection into the generated config.

## Syntax

```powershell
# show the project template catalog
devkit new-project list

# scaffold a project template
devkit new-project --type Shared --name "Contoso.Shared" --solution "MySolution.slnx"
devkit new-project --type Server --name "Contoso.Server" --solution "MySolution.slnx" --out "src"
```

## Options

| Option | Description | Example |
|---|---|---|
| `[list]` | First positional argument — show the available project templates. | `list` |
| `--type` | Template type id — run `devkit new-project list` to see all types. | `--type Shared` |
| `--name` | Project name (default suggestion: `{SolutionName}.{Type}`). | `--name "Contoso.Shared"` |
| `--solution` | Solution file (`.sln`/`.slnx`) the project is registered in. Required for scaffolding. | `--solution "MySolution.slnx"` |
| `--out` | Output directory (default: current directory). | `--out "src"` |

No `--json`/`--profile` and no connection arguments are required. When the
terminal is interactive and a required value is missing, the command prompts
(like the VSIX wizard); redirected or `--plain` runs fail with clear errors
instead.

## Project Template Catalog

| # | Type (`--type`) | Description |
|---|---|---|
| 1 | `Shared` | Shared project (.shproj): plugin core, entities, DevKit.Cli.json setup |
| 2 | `Console` | .NET Framework 4.6.2 console project connected to Dataverse |
| 3 | `ConsoleCore` | .NET 10 console project connected to Dataverse (cross-platform) |
| 4 | `Server` | Plugin assembly project (plugins, workflows, custom actions/apis, data providers) |
| 5 | `Package` | Dataverse Package Deployer project |
| 6 | `WebResource` | JavaScript web resource project (devkit.js + form/webapi generators + deploy) |
| 7 | `SharedTest` | Shared test project (.shproj): FakeXrmEasy base, faker and plugin context helpers |
| 8 | `ProxyTypes` | Early-bound proxy types project (devkit modelbuilder runner) |
| 9 | `Test` | Unit test project for the server project (MSTest + FakeXrmEasy) |
| 10 | `UiTest` | UI automation test project (Selenium + Dynamics365.UIAutomation) |
| 11 | `SolutionPackager` | Solution packager project (extract/pack via PAC CLI) |
| 12 | `Report` | SSRS report project (download/upload reports via CLI) |
| 13 | `WebResourceTs` | TypeScript web resource project (build.js + devkit.ts + generators + deploy) |

Notes:

- The `Server` template requires a `Shared` project; when one is missing the
  command offers to scaffold it into the same `--solution`.

## Related Pages

- [cli-new-item](cli-new-item) — scaffold item templates into a project
- [Project-Templates](Project-Templates)

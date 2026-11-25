## Purpose

`devkit new-project` scaffolds a DevKit project such as Shared, Server, or DataverseTest and registers it in the required `--solution`. The `list` command displays the catalog without a connection. Project creation uses normal CLI Dataverse authentication. Some templates also offer a separate connection prompt for the generated configuration.

## Syntax

```powershell
# show the project template catalog
devkit new-project list

# scaffold a project template
devkit new-project --type Shared --name "Contoso.Shared" --solution "MySolution.slnx"
devkit new-project --type Server --name "Contoso.Server" --solution "MySolution.slnx" --out "src"

# DataverseFakes.Community test project
devkit new-project --type DataverseTest --name Contoso.Tests --solution Contoso.slnx
```

## Options

| Option | Description | Example |
|---|---|---|
| `[list]` | First positional argument — show the available project templates. | `list` |
| `--type` | Template type id — run `devkit new-project list` to see all types. | `--type Shared` |
| `--name` | Project name. DataverseTest suggests `{SolutionName}.DataverseTests` in an interactive terminal. | `--name "Contoso.Tests"` |
| `--solution` | Solution file (`.sln`/`.slnx`) the project is registered in. Required for scaffolding. | `--solution "MySolution.slnx"` |
| `--out` | Output directory. For DataverseTest, the default is the solution directory. | `--out "tests"` |
| `--server-project` | Server `.csproj` for DataverseTest. Supply an absolute path or a path relative to the selected solution. | `--server-project "src/Contoso.Server/Contoso.Server.csproj"` |

Supply authentication through CLI options or the project `.env`. The command does not require `--json` or `--profile`. An interactive terminal prompts for missing values. Redirected or `--plain` runs report missing values as errors. [CLI Commands](CLI-Commands)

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
| 14 | `DataverseTest` | MSTest project using DataverseFakes.Community with its own test helpers |

Notes:

- The `Server` template requires a `Shared` project; when one is missing the
  command offers to scaffold it into the same `--solution`.
- `DataverseTest` uses a Server project, the production Shared project imported by that Server, and a ProxyTypes project. The existing `Test` and `SharedTest` templates use FakeXrmEasy. [Dataverse Test Project](Dataverse-Test-Project-Template)

## Related Pages

- [cli-new-item](cli-new-item) — scaffold item templates into a project
- [Project-Templates](Project-Templates)

## Purpose

`devkit new-project` scaffolds a DevKit project such as Shared, Server, or DataverseTest and adds it to an existing solution. The `list` and `--help` modes work offline. Creating a project connects to Dataverse first. Some templates also offer a separate connection prompt for the generated configuration.

## Syntax

```powershell
# inspect the command and list the template IDs
devkit new-project --help
devkit new-project list --plain

# scaffold a project template
devkit new-project --type Shared --name "Contoso.Shared" --solution "MySolution.slnx"
devkit new-project --type Server --name "Contoso.Server" --solution "MySolution.slnx" --out "src"

# DataverseFakes.Community test project
devkit new-project --type DataverseTest --name Contoso.DataverseTests --solution Contoso.slnx --plain
```

## Options

| Option | Description | Example |
|---|---|---|
| `[list]` | List project templates without connecting to Dataverse. | `list` |
| `-h`, `--help` | Show command syntax, options, and examples. | `--help` |
| `--type` | Template ID from `devkit new-project list`. | `--type DataverseTest` |
| `--name` | Project name. DataverseTest suggests `<SolutionName>.DataverseTests` in an interactive terminal. | `--name Contoso.DataverseTests` |
| `--solution` | Solution file (`.sln`/`.slnx`) the project is registered in. Required for scaffolding. | `--solution "MySolution.slnx"` |
| `--out` | Output directory. For DataverseTest, the default is the solution directory. | `--out "tests"` |
| `--server-project` | Server `.csproj` for DataverseTest. Supply an absolute path or a path relative to the selected solution. | `--server-project "src/Contoso.Server/Contoso.Server.csproj"` |
| `--plain` | Print plain text and disable scaffold prompts. | `--plain` |

Supply authentication through CLI connection options or the project `.env`. Scaffolding works without `--json` or `--profile`. An interactive terminal prompts for missing values. With redirected input or `--plain`, supply `--type`, `--name`, and `--solution` explicitly. [Common CLI options](CLI-Commands#common-options)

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

- The `Server` template requires a `Shared` project. In an interactive terminal, the command can offer to scaffold it into the same solution.
- `DataverseTest` uses a Server project, the production Shared project imported by that Server, and a ProxyTypes project with its `ProxyTypesAssembly` marker. The existing `Test` and `SharedTest` templates use FakeXrmEasy.
- For `DataverseTest`, DevKit selects the unique `<SolutionName>.Server` match or the sole eligible Server project. When several are eligible and there is no unique match, the interactive CLI asks you to choose. With `--plain` or redirected input, supply `--server-project` in that case. [Dataverse Test Project](Dataverse-Test-Project-Template)

## Related Pages

- [cli-new-item](cli-new-item) — scaffold item templates into a project
- [Project-Templates](Project-Templates)

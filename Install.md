DynamicsCrm.DevKit is distributed as four developer tools. You can install only the parts you need, but most teams use the VSIX for Visual Studio work and the CLI for repeatable automation.

| Tool | Package / artifact | Install when you need |
|---|---|---|
| Visual Studio extension | [`DynamicsCrm.DevKit` VSIX](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit) | Project templates, item templates, T4 customization, connection management, and Visual Studio context-menu commands. |
| Visual Studio report upload extension | [`DynamicsCrm.DevKit.2019` VSIX](https://github.com/phuocle/Dynamics-Crm-DevKit/releases) | Lightweight report upload command for `.rdl` files. Use when maintaining SSRS reports with Visual Studio 2019-era Report Authoring tooling. |
| CLI | [`DynamicsCrm.DevKit.Cli`](https://www.nuget.org/packages/DynamicsCrm.DevKit.Cli) | `devkit` command-line automation for deployment, generators, web resources, reports, solution packaging, modelbuilder, and MCP. |
| DevKit tools | [`DynamicsCrm.DevKit.Tool`](https://www.nuget.org/packages/DynamicsCrm.DevKit.Tool) | `devkit-tool` companion utilities such as documentation generation, code documentation, minification, coverage conversion, password decryption, and other helper commands. |
| Roslyn analyzers | [`DynamicsCrm.DevKit.Analyzers`](https://www.nuget.org/packages/DynamicsCrm.DevKit.Analyzers) | DEVKIT1001-DEVKIT1021 compile-time diagnostics for Dataverse plugins, workflows, Custom APIs, and related server-side code. |

## Official Links

Use the official package pages when installing or verifying the latest published version:

* [Visual Studio Marketplace: DynamicsCrm.DevKit](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit)
* [GitHub Releases: DynamicsCrm.DevKit.2019 report upload VSIX](https://github.com/phuocle/Dynamics-Crm-DevKit/releases)
* [NuGet: DynamicsCrm.DevKit.Cli](https://www.nuget.org/packages/DynamicsCrm.DevKit.Cli)
* [NuGet: DynamicsCrm.DevKit.Tool](https://www.nuget.org/packages/DynamicsCrm.DevKit.Tool)
* [NuGet: DynamicsCrm.DevKit.Analyzers](https://www.nuget.org/packages/DynamicsCrm.DevKit.Analyzers)

## Visual Studio Extension

[![Visual Studio Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/PhuocLe.DynamicsCrmDevKit?label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit)
[![Visual Studio Marketplace Downloads](https://img.shields.io/visual-studio-marketplace/d/PhuocLe.DynamicsCrmDevKit)](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit)
[![Visual Studio Marketplace Rating](https://img.shields.io/visual-studio-marketplace/r/PhuocLe.DynamicsCrmDevKit)](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit)

Install the VSIX from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=PhuocLe.DynamicsCrmDevKit) or from a release package. After installation, restart Visual Studio.

The VSIX adds:

* DynamicsCrm.DevKit project templates.
* DynamicsCrm.DevKit item templates.
* T4 template customization support.
* VSIX commands for deploying, generating, adding registration attributes, and opening related DevKit actions.
* The connection dialog that writes the solution-level `DynamicsCrm.DevKit.json` file.

Start here when you create Dataverse projects from Visual Studio.

## Report Upload VSIX

`DynamicsCrm.DevKit.2019` is a separate lightweight VSIX for uploading existing `.rdl` files to existing Dataverse reports. It exists because Dynamics 365 Report Authoring and SSRS report design workflows still depend on Visual Studio 2019-era tooling. The extension also offers install targets for newer Visual Studio versions, but its scope remains report upload only.

This VSIX is distributed only through [GitHub Releases](https://github.com/phuocle/Dynamics-Crm-DevKit/releases). It is not published to Visual Studio Marketplace.

## CLI

[![NuGet CLI](https://img.shields.io/nuget/v/DynamicsCrm.DevKit.Cli?label=CLI)](https://www.nuget.org/packages/DynamicsCrm.DevKit.Cli)

Install the CLI as a .NET global tool:

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Cli
```

Package page: [DynamicsCrm.DevKit.Cli on NuGet](https://www.nuget.org/packages/DynamicsCrm.DevKit.Cli)

Update an existing installation:

```powershell
dotnet tool update --global DynamicsCrm.DevKit.Cli
```

Verify:

```powershell
devkit --help
```

The CLI command name is `devkit`. It uses modern command syntax such as:

```powershell
devkit server --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile DEBUG
```

The CLI also keeps compatibility with older `/arg:value` syntax for existing scripts.

## DevKit Tools

[![NuGet Tool](https://img.shields.io/nuget/v/DynamicsCrm.DevKit.Tool?label=Tool)](https://www.nuget.org/packages/DynamicsCrm.DevKit.Tool)

Install the companion tool package:

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Tool
```

Package page: [DynamicsCrm.DevKit.Tool on NuGet](https://www.nuget.org/packages/DynamicsCrm.DevKit.Tool)

Update:

```powershell
dotnet tool update --global DynamicsCrm.DevKit.Tool
```

Verify:

```powershell
devkit-tool --help
```

Use this package for utility commands that support the development workflow but are not Dataverse deployment commands.

## Analyzers

[![NuGet Analyzers](https://img.shields.io/nuget/v/DynamicsCrm.DevKit.Analyzers?label=Analyzers)](https://www.nuget.org/packages/DynamicsCrm.DevKit.Analyzers)

Install analyzers in each project that should be validated at build time:

```powershell
dotnet add package DynamicsCrm.DevKit.Analyzers
```

Package page: [DynamicsCrm.DevKit.Analyzers on NuGet](https://www.nuget.org/packages/DynamicsCrm.DevKit.Analyzers)

For Visual Studio projects, you can also add the NuGet package from the NuGet Package Manager UI.

The analyzer package is intentionally project-scoped. Add it to plugin, workflow, Custom API, custom action, data provider, or shared server-side projects where DEVKIT diagnostics should run.

## Recommended Setup

For a normal developer workstation:

```powershell
dotnet tool install --global DynamicsCrm.DevKit.Cli
dotnet tool install --global DynamicsCrm.DevKit.Tool
```

Then install the VSIX in Visual Studio and add `DynamicsCrm.DevKit.Analyzers` to the Dataverse server-side projects that should be checked during build.

Next: configure authentication in [Connection](Connection), then review the project configuration files in [Configuration](Configuration).

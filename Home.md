DynamicsCrm.DevKit is a Dataverse / Dynamics 365 development toolkit for building, deploying, testing, documenting, and maintaining Dataverse projects from Visual Studio, the command line, and AI-assisted workflows.

The project is organized around the daily work of a Dataverse developer. The VSIX extension gives you Visual Studio project templates, item templates, T4 customization, and context menu commands for common actions such as deploying web resources or adding `CrmPluginRegistration` attributes. The CLI provides repeatable automation for code generation, server-side deployment, web resources, model building, reports, solution packaging, and compatibility commands. The same CLI also hosts the MCP server, exposing Dataverse-aware tools for AI agents.

DevKit also includes companion tools for documentation generation, code documentation, coverage conversion, minification, password decryption, entity scaffolding, and solution layer inspection. Analyzer rules `DEVKIT1001` through `DEVKIT1021` help catch Dataverse plugin and workflow issues early, such as unsafe plugin registrations, unsupported image usage, expensive SDK patterns, missing tracing, blocked sandbox operations, and other runtime risks.

If you are new to the project, start with Install, Connection, and Configuration. If you are creating a solution in Visual Studio, go to VSIX first. If you are automating build/deploy tasks, go to CLI. If you are validating code quality, go to Analyzers. The Tutorials section ties the pieces together through practical Dataverse scenarios.

## Start Here

| Page | Use it for |
|---|---|
| [Install](Install-DynamicsCrm-DevKit) | Install the Visual Studio extension and prepare the local development environment. |
| [Connection](Connection) | Configure Dataverse connection profiles used by the VSIX, CLI, and automation tasks. |
| [Configuration](DynamicsCrm.DevKit.json) | Understand the solution-level DevKit configuration file used by generated projects. |

## Main Areas

| Area | What you will find |
|---|---|
| [Tutorials](Tutorials) | Practical walkthroughs that combine templates, generated code, deployment, testing, and Dataverse configuration. |
| [VSIX](Vsix) | Visual Studio project templates, item templates, T4 template customization, and right-click commands. |
| [CLI](CLI) | Command-line automation and MCP server documentation for repeatable local, CI, and AI-assisted workflows. |
| [Tools](Tools) | Companion `devkit-tool` commands for docs, coverage, minification, entity scaffolding, and solution diagnostics. |
| [Analyzers](Analyzers) | Roslyn diagnostics for Dataverse plugin, workflow, HTTP, SDK, tracing, image, and sandbox best practices. |

## VSIX Details

| Page | Use it for |
|---|---|
| [Project Templates](Projects-Template) | Choose the correct Visual Studio project type for shared code, server code, packages, web resources, tests, reports, and solution packaging. |
| [Item Templates](Items-Template) | Add generated classes and files such as plugins, workflow activities, Custom APIs, data providers, tests, JavaScript, and TypeScript assets. |
| [T4 Templates](T4) | Customize generated C# item template code, including team-specific plugin frameworks and Package Project scenarios with NuGet dependencies. |
| [VSIX Commands](Vsix-Commands) | Understand Visual Studio context menu commands such as deploy web resource, deploy TypeScript release, and add `CrmPluginRegistration`. |

## CLI Details

| Page | Use it for |
|---|---|
| [CLI Commands](CLIs) | Learn the `devkit` commands for generation, deployment, model building, web resources, reports, solutions, and legacy aliases. |
| [MCP Tools](MCPs) | Browse the MCP tools hosted by the CLI for Dataverse-aware AI agent workflows. |

## Reference

| Page | Use it for |
|---|---|
| [HowTos](HowTos) | Short task-focused notes. |
| [FAQ](FAQ) | Common questions and answers. |

## Where should I start?

Start with [Install](Install), [Connection](Connection), and [Configuration](Configuration). Then use [VSIX](VSIX) for Visual Studio work, [CLI](CLI) for automation, and [Tutorials](Tutorials) for end-to-end examples.

## Where is the full list of wiki pages?

Use [Wiki Map](Wiki-Map). It is generated from the wiki repository and lists every public documentation page link in alphabetical order.

## Why are some wiki files stored in folders?

Folders are only used to keep the wiki repository maintainable. For example, project template pages live under the `projects` folder and item template pages live under the `items` folder.

GitHub Wiki page URLs should still use the page slug, not the folder path. Link to:

```markdown
[Server Project Template](Server-Project-Template)
```

Do not link to:

```markdown
[Server Project Template](projects/Server-Project-Template)
```

## Why does the sidebar show only a small number of links?

The sidebar is intentionally curated for human navigation. It shows the main entry points and a few high-interest pages such as [Debug Plugin](howto-debug-plugin). Use [Wiki Map](Wiki-Map) when you need the full page list.

## Where are Visual Studio template docs?

Use [Project Templates](Project-Templates) for project templates and [Item Templates](Item-Templates) for item templates. T4 customization docs are under [T4 Templates](T4-Templates).

## Which template should I use for plugin development?

Use [Shared Project Template](Shared-Project-Template) for generated entities and shared helpers, [Server Project Template](Server-Project-Template) for the plugin assembly, and [C# Plugin Item Template](CSharp-Plugin-Item-Template) for the plugin class.

If the plugin needs NuGet dependencies, use [Package Project Template](Package-Project-Template).

## How do I debug a plugin from Plugin Trace Log?

Use [Debug Plugin](howto-debug-plugin). DevKit can write the plugin execution context as JSON into Plugin Trace Log, then replay it from a [Console Project Template](Console-Project-Template). If an AI agent is connected to DevKit MCP, paste the Plugin Trace Log URL and ask it to extract the JSON with [get_context](mcp_get_context) (`action='parse_url'`) and [inspect_diagnostics](mcp_inspect_diagnostics) (`resource='plugin_traces'`), or invoke the built-in `debug_plugin_error` MCP prompt.

## Where are command docs?

Use [VSIX Commands](VSIX-Commands), [CLI Commands](CLI-Commands), and [MCP Tools](MCP-Tools).

## What is the difference between CLI and MCP?

[CLI](CLI) is the command-line automation surface for generation, deployment, model building, reports, solution packaging, and web resources.

[MCP Tools](MCP-Tools) are Dataverse-aware tools hosted by the CLI so AI agents can inspect metadata, records, plugins, forms, views, roles, trace logs, and other environment state through controlled operations.

## Which connection type is best for CI/CD?

Use `ClientSecret`. Store the environment URL, client ID, and client secret in the pipeline secret store. See [Connection](Connection) and [Tutorial 14](Tutorial-14).

## Should I commit DevKit configuration files?

Usually commit `DynamicsCrm.DevKit.Cli.json` because it defines repeatable project automation profiles. Treat `DynamicsCrm.DevKit.json` as developer-local when it contains real connection secrets. See [Configuration](Configuration) for the current file roles.

## How is Wiki Map updated?

Run `.agents\skills\devkit-skill-shared\scripts\Update-Wiki-Map.ps1` from the repository. The script regenerates [Wiki Map](Wiki-Map) from the wiki files and excludes internal pages such as `update.prompt`.

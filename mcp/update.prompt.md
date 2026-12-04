# Update the DevKit MCP wiki documentation

Read `AGENTS.md` and [the tool page template](mcp_template_doc). The Wiki is its own Git submodule. Resolve these paths from the active v5 workspace.

## 1. Verify the installed CLI

```powershell
devkit mcp --tools
devkit mcp --setup-guide
devkit mcp --prompts
```

Use the tool catalog for the enabled names and titles, the setup guide for connection modes and client configuration, and the prompt list for built-in playbooks. These commands work offline.

## 2. Export protocol metadata

Use the installed CLI assembly and the matching MCP SDK. Register tools, resources, and prompts from the assembly, and apply the catalog configuration from `McpServerHost.ConfigureToolCatalog`. Read the resulting protocol metadata from the SDK collections. This includes the schema enrichment used by the server. The setup in `McpInputSchemaEnricherTests` shows how to construct the same tool catalog offline.

When the user explicitly requests a live probe, obtain `tools/list`, `resources/list`, and `resources/templates/list` from the same installed server. Compare the server build with the CLI build first. Save any temporary metadata outside the Wiki directory.

Check the exported names and titles against `devkit mcp --tools`. Use source and applicable tests to verify routing, safety behavior, output and examples. The `DynamicsCrm.DevKit.Docs/TestAllMcpCall*` directories contain historical captures for their respective builds.

## 3. Update pages and navigation

- Use `mcp_<exact_name>.md` for each enabled tool. Follow the template and copy the exact description and schema from the export.
- Preserve existing URLs for removed tools. When the source identifies a replacement, make the old page a migration guide with the current tool, resource/action/mode and important parameter changes. Report any old page without a verified replacement.
- Update the catalog in `MCP-Tools.md` in the order printed by `devkit mcp --tools`. Use one row per enabled tool and put former names in the migration table.
- Update `cli/cli-mcp.md` if the setup or command options changed. Refresh `Wiki-Map.md` when adding Wiki pages.

## 4. Validate

Compare the catalog, descriptions, parameter tables and embedded JSON schemas against the export. Check examples against the advertised schema and the selected resource or action in source. Confirm that referenced resources and linked Wiki pages resolve, that migration pages lead to enabled tools, and that generated pages include the template sections. Keep Wiki files in UTF-8 without a BOM and use CRLF. Inspect the rendered catalog and representative tool pages.

Report the enabled tool count, pages created or updated, former tool pages, verification, and any source/metadata discrepancies. Follow `AGENTS.md` for component verification and Git operations.

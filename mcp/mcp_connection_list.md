## Summary

| Field | Value |
|---|---|
| Tool name | `connection_list` |
| MCP title | `List connection groups, aliases and effective policy` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ConnectionListTool.cs` |
| Estimated token count | `~320 tokens (installed SDK tool JSON, o200k_base, measured 2026-11-27)` |
| Last verified | `2026-11-27 (installed CLI metadata)` |

## MCP Tool Description (Exact)

```text
List configured .env connection groups, aliases, startup selection and effective per-group policy without connecting or authenticating. File changes require restarting the server.

WHEN TO USE:
- Discover connection IDs and aliases before targeting another environment
- Inspect effective mutation protection and configured versus applied impersonation

RELATED TOOLS:
- whoami → verify the selected connection's live identity and runtime
- get_tables → compare metadata by passing a connection ID or alias as env
```

## Parameters

This tool takes no input parameters.

## Input Schema

```json
{
  "type": "object",
  "properties": {}
}
```

## Related MCP Resources

This tool does not require any MCP resources.

## When To Use

- Find the startup connection and the IDs or aliases accepted by the `env` argument.
- Inspect mutation protection and impersonation settings for each group.

## Notes

- Reads connection information from the server startup configuration. Restart the server to load changes to the configuration.

## Example

```json
{}
```

## Output

Returns `startupEnv`, `groups`, and `summary`. Each group includes its environment selector, alias, and effective policy.

## Prompt Examples

- "List the configured environments and identify the startup connection."
- "Which alias should I pass to target the UAT environment?"
- "Which environment groups have dry-run enabled?"

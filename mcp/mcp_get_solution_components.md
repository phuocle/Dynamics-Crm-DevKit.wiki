## Summary

| Field | Value |
|---|---|
| Tool name | `get_solution_components` |
| MCP title | `List all components inside a solution` |
| Category | `standard` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetSolutionComponentsTool.cs` |
| Estimated token count | `~236 tokens (tools/list tool JSON, o200k_base, measured 2026-06-18)` |
| Last verified | `2026-06-18` |

## MCP Tool Description (Exact)

```text
List components in a Dataverse solution. Returns: solution info + count-per-type summary + detail (componentType, objectId, name). Full Entity components (rootComponentBehavior=0) listed as-is — use get_tables for sub-components.

WHEN TO USE:
- Audit solution contents before packaging/deploying
- Find objectIds for plugins, web resources, workflows
- Identify unmanaged customizations before importing managed solutions

FUZZY/AMBIGUITY:
- solution_name resolves Display Name contains first, then unique name contains. Ambiguity returns IsError=true with candidates.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `solution_name` | `string` | Yes | `-` | Solution unique/display name; multiple matches return choices. |
| `include_active_layers` | `boolean` | No | `false` | Add ActiveLayer (Yes/No) via msdyn_componentlayer. Active = unmanaged customization exists. |
| `active_layers_only` | `boolean` | No | `false` | Show only active-layer components; implies include_active_layers. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "solution_name": {
      "type": "string",
      "description": "Solution unique/display name; multiple matches return choices."
    },
    "include_active_layers": {
      "type": "boolean",
      "description": "Add ActiveLayer (Yes/No) via msdyn_componentlayer. Active = unmanaged customization exists.",
      "default": false
    },
    "active_layers_only": {
      "type": "boolean",
      "description": "Show only active-layer components; implies include_active_layers.",
      "default": false
    }
  },
  "required": [
    "solution_name"
  ]
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Audit solution contents before packaging/deploying
- Find objectIds for plugins, web resources, workflows
- Identify unmanaged customizations before importing managed solutions

## Notes

- FUZZY/AMBIGUITY: solution_name resolves Display Name contains first, then unique name contains. Ambiguity returns IsError=true with candidates.

## Example

```json
{
  "solution_name": "string"
}
```

## Output

Returns `CallToolResult` from the MCP server. The response content and structured fields follow the tool implementation and model returned by `GetSolutionComponentsTool.get_solution_components`.

## Prompt Examples

- "List components in this solution and flag any active unmanaged layers."
- "Show the component type summary for this solution before packaging it."
- "Find whether this web resource or workflow is included in the solution."

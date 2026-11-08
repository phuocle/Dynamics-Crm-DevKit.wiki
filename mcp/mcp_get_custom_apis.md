## Summary

| Field | Value |
|---|---|
| Tool name | `get_custom_apis` |
| MCP title | `List custom API definitions` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetCustomApisTool.cs` |
| Estimated token count | `~651 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List modern Custom API definitions or inspect one API's parameters and plugin binding.

WHEN TO USE:
- Inspect a Custom API's request/response parameters and plugin binding before registering or invoking it
- Discover Custom APIs bound to a specific entity
- Distinguish modern Custom APIs from legacy workflow Custom Actions

For Custom API and related server-logic inspection modes, read docs://server_logic_guide.

RELATED TOOLS:
- get_messages → legacy workflow Custom Actions (category=3) + SDK messages
- get_plugins → plugin assemblies/types/steps registered on these APIs
- get_workflows → classic workflow definitions
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `api_name` | `string` | No | `""` | Display Name or unique name → detail. Empty = list. |
| `entity_name` | `string` | No | `""` | Bound entity Display/logical name. Empty = all. |
| `include_microsoft` | `boolean` | No | `false` | Include managed APIs. Default false. |
| `status` | `string` | No | `"active"` | 'active' / 'inactive' / 'all'. |
| `max_records` | `integer` | No | `100` | 1-500. Default 100. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "api_name": {
      "description": "Display Name or unique name → detail. Empty = list.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Bound entity Display/logical name. Empty = all.",
      "type": "string",
      "default": ""
    },
    "include_microsoft": {
      "description": "Include managed APIs. Default false.",
      "type": "boolean",
      "default": false
    },
    "status": {
      "description": "'active' / 'inactive' / 'all'.",
      "type": "string",
      "default": "active"
    },
    "max_records": {
      "description": "1-500. Default 100.",
      "type": "integer",
      "default": 100
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The exact description says to read docs://server_logic_guide for Custom API and related server-logic inspection modes. |

## When To Use

- List modern Custom APIs with unique name, binding type (Global/Entity/EntityCollection), bound entity, function vs action, processing type, and plugin type.
- Inspect one API's request parameters and response properties (type, optional flag, description) before registering or invoking it.
- See the plugin binding in detail: type full name, assembly name/version, isolation mode, and owning solution.
- Discover Custom APIs bound to a specific entity via the `entity_name` filter.

## Notes

- `api_name` resolves Display Name or unique name into detail mode; an unmatched name returns the resolver `[Error]` with a hint to list mode (`api_name` empty).
- By default managed APIs are excluded (`ismanaged=0`); set `include_microsoft=true` to include managed APIs such as Microsoft-owned ones.
- `status` defaults to `active` and accepts active/inactive/all; anything else is rejected with a hint. `max_records` is clamped to 1-500 (default 100).
- `entity_name` is resolved Display Name first and filters server-side on `boundentitylogicalname`; unresolvable names hint at get_tables.
- Read-only; in detail mode `requestParameters`/`responseProperties` are omitted when empty, and the summary counts both, e.g. `2 request params, 1 response properties.`

## Example

```json
{
  "api_name": "v4_AccountCustomApi"
}
```

## Output

Success returns structured `GetApisResult` JSON: `totalCount`, `entityFilter` (when filtered), and `apis[]` — list entries carry customApiId, uniqueName, displayName, bindingType, boundEntity, isFunction, isPrivate, processingType, pluginType, status; detail entries add description, owner, solution, pluginTypeName/pluginTypeFullName/pluginAssemblyName/Version/IsolationMode, `requestParameters[]`, and `responseProperties[]`; `summary` starts with `[Success]`, e.g. `[Success] active custom APIs (entity: account): 1 found.`
Errors return `[Error]` plus `[Hint]` — invalid status, unmatched api_name, or unresolvable entity_name.

## Prompt Examples

- "Show me how to use `get_custom_apis` to inspect the request parameters of my account custom API before calling it."
- "Use `get_custom_apis` to list every custom API bound to the contact table."
- "Check which plugin assembly backs this Custom API with `get_custom_apis` and summarize what I should do next."

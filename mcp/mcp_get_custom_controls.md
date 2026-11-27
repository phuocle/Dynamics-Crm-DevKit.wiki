## Summary

| Field | Value |
|---|---|
| Tool name | `get_custom_controls` |
| MCP title | `Discover installed PCF controls` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetCustomControlsTool.cs` |
| Estimated token count | `~578 tokens (installed SDK tool JSON, o200k_base, measured 2026-11-27)` |
| Last verified | `2026-11-27 (installed CLI metadata)` |

## MCP Tool Description (Exact)

```text
Find installed field or dataset PCF controls and read their manifest properties, datasets, and property sets. Use the exact returned name with manage_form and the manage_custom_control operation.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `name` | `string` | No | `""` | Filter by the registered PCF name. |
| `name_match` | `string` | No | `"contains"` | Name match: contains (default), prefix, or exact. |
| `kind` | `string` | No | `""` | Control kind: field or dataset. |
| `data_type` | `string` | No | `""` | Compatible bound field type, such as SingleLine.Text or Lookup.Simple. |
| `env` | `string` | No | `null` | Optional .env connection group: numeric id such as "1", alias such as "prod", or "default" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "name": {
      "description": "Filter by the registered PCF name.",
      "type": "string",
      "default": ""
    },
    "name_match": {
      "description": "Name match: contains (default), prefix, or exact.",
      "type": "string",
      "default": "contains"
    },
    "kind": {
      "description": "Control kind: field or dataset.",
      "type": "string",
      "default": ""
    },
    "data_type": {
      "description": "Compatible bound field type, such as SingleLine.Text or Lookup.Simple.",
      "type": "string",
      "default": ""
    },
    "env": {
      "description": "Optional .env connection group: numeric id such as \"1\", alias such as \"prod\", or \"default\" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups.",
      "type": "string",
      "default": null
    }
  }
}
```

## Related MCP Resources

This tool does not require any MCP resources.

## When To Use

- Find the registered name and manifest parameters before binding a PCF to an entity form with [manage_form](mcp_manage_form).
- Filter field components by a compatible bound column type. Use `kind="dataset"` to find subgrid components.

## Notes

- Queries the selected Dataverse environment. Use `env` to select a different configured connection.
- Name filters support contains, prefix, and exact matching. Field type filters resolve manifest type groups.
- An unreadable manifest appears with `manifestError` so the remaining results can still be used.

## Example

Find a dataset component by registered name prefix.

```json
{
  "name": "contoso_",
  "name_match": "prefix",
  "kind": "dataset"
}
```

## Output

Returns `totalCount`, `customControls`, and `summary`. Each control includes `customControlId`, `name`, `version`, `kind`, `compatibleDataTypes`, `properties`, and `datasets`. Dataset entries include `propertySets`.

## Prompt Examples

- "Find installed PCFs with a bound property compatible with a single line of text."
- "Find installed Contoso dataset controls and show the properties I can map to a subgrid."
- "Look up this PCF by exact name and identify which parameters are required for binding."

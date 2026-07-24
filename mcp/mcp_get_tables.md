## Summary

| Field | Value |
|---|---|
| Tool name | `get_tables` |
| MCP title | `Inspect table metadata, columns, and relationships` |
| Category | `basic` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetTablesTool.cs` |
| Estimated token count | `~266 tokens (tools/list tool JSON, o200k_base, measured 2026-06-18)` |
| Last verified | `2026-06-18` |

## MCP Tool Description (Exact)

```text
Dataverse entity metadata. entity_name empty = list. Set = detail (attributes, relationships, alternate keys). Returns structured JSON in structuredContent — AI parses and displays to user.

DETAIL LEVELS (detail_level, detail mode only):
- compact (default): Display Name, Schema Name, Logical Name, Type, required, isValidForCreate/Update only (~2KB for 50 attrs)
- standard: + requiredLevel, constraints, lookup targets, picklist options (no option colors, no audit/security/sortable flags, no formula/default details) (~8KB)
- full: all metadata including audit, formula, security, default values, option colors, description, min/max/precision/behavior (~40KB)

FILTER (detail mode):
- Single value: prefix match on attribute logical names (e.g. 'v5_' matches v5_name, v5_code)
- Multi-value (comma/pipe/semicolon separated): word-boundary match on logical name + exact match on display name (e.g. 'regarding,direction' matches regardingobjectid, directioncode; 'to' does NOT match attachmentopencount)

WHEN TO USE:
- Discover entity/attribute names before building FetchXML
- Find join columns, picklist options, required fields, primary key
- Audit settings on a set of entities (use names= with solution entity list, detail_level='full')
- Clone or copy a column from one entity to another (detail_level='full' required)
- AI MUST use get_tables for entity/attribute metadata — do NOT use execute_webapi with EntityDefinitions

CLONE / COPY COLUMNS:
- To clone or copy a column from entity B to entity C, AI MUST read the source column with detail_level='full' first.
- Full mode returns all metadata required by upsert_column: type, length, precision, picklist options, lookup targets, formula definition, default value, audit/security/sortable flags, etc.
- Compact and standard modes do NOT include enough metadata for safe cloning.

FORMULA CLONE (Calculated/Rollup/PowerFx):
- Formula columns expose `formulaDefinition` as `table_logical_name:column_logical_name`; raw formula XML/text is never returned.
- Pass this reference unchanged to upsert_column's `formula_definition`. The server retrieves the source formula and kind directly from Dataverse and rewrites them for the target column. Do not parse or construct formula content.
- `formula_source_type` is only needed when intentionally creating an empty formula column without `formula_definition`.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Logical name → detail mode. Empty = list mode. |
| `filter` | `string` | No | `""` | LIST: keyword filter on entity. DETAIL: single value = prefix match on logical names; comma/pipe/semicolon-separated = word-boundary match on logical name + exact match on display name. |
| `custom_only` | `boolean` | No | `false` | LIST: only custom entities. |
| `include_intersect` | `boolean` | No | `false` | LIST: include N:N intersect entities. |
| `names` | `string` | No | `""` | LIST: comma-separated logical names. Overrides filter/custom_only. |
| `detail_level` | `string` | No | `"compact"` | DETAIL: `'compact'` (Display Name, Schema Name, Logical Name, Type, required, isValidForCreate/Update), `'standard'` (+ requiredLevel, constraints, lookup targets, picklist options), `'full'` (all metadata including audit, formula, security, default values, option colors, description, min/max/precision/behavior). |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "type": "string",
      "description": "Logical name → detail mode. Empty = list mode.",
      "default": ""
    },
    "filter": {
      "type": "string",
      "description": "LIST: keyword filter on entity. DETAIL: single value = prefix match on logical names; comma/pipe/semicolon-separated = word-boundary match on logical name + exact match on display name.",
      "default": ""
    },
    "custom_only": {
      "type": "boolean",
      "description": "LIST: only custom entities.",
      "default": false
    },
    "include_intersect": {
      "type": "boolean",
      "description": "LIST: include N:N intersect entities.",
      "default": false
    },
    "names": {
      "type": "string",
      "description": "LIST: comma-separated logical names. Overrides filter/custom_only.",
      "default": ""
    },
    "detail_level": {
      "type": "string",
      "description": "DETAIL: 'compact' (default, Display Name, Schema Name, Logical Name, Type, required, isValidForCreate/Update), 'standard' (+ requiredLevel, constraints, lookup targets, picklist options), 'full' (all metadata including audit, formula, security, default values, option colors, description, min/max/precision/behavior).",
      "default": "compact"
    }
  },
  "required": []
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Discover entity/attribute names before building FetchXML
- Find join columns, picklist options, required fields, primary key
- Audit settings on a set of entities (use names= with solution entity list)

## Notes

- Use the exact MCP description and parameter schema above as the authoritative contract.

## Example

```json
{
  "entity_name": "string"
}
```

## Output

Returns `Task<CallToolResult>` from the MCP server. The response content and structured fields follow the tool implementation and model returned by `GetTablesTool.get_tables`.

## Prompt Examples

- "Show metadata for the Account table, including attributes and relationships."
- "List custom tables that have auditing enabled."
- "Find the logical name and option values for fields containing Status."

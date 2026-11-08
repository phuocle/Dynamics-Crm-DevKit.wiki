## Summary

| Field | Value |
|---|---|
| Tool name | `get_tables` |
| MCP title | `Inspect table metadata, columns, and relationships` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetTablesTool.cs` |
| Estimated token count | `~1330 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Dataverse entity metadata. entity_name empty = list; set = detail (attributes, relationships, alternate keys).

WHEN TO USE:
- Discover entity/attribute names before building FetchXML or calling other tools
- Find join columns, picklist options, required fields, primary key, lookup targets
- Clone or copy a column (detail_level='full' required — compact/standard lack clone metadata)
- AI MUST use get_tables for entity/attribute metadata — do NOT use execute_webapi with EntityDefinitions

RELATED TOOLS:
- manage_column → create/update columns (pass formula_definition unchanged from full mode)
- manage_table → create/update tables
- manage_relationship → create/update relationships
- execute_fetchxml → query data once you know attribute names
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Logical name → detail mode. Empty = list mode. |
| `filter` | `string` | No | `""` | LIST: keyword filter on entity. DETAIL: single value = prefix match on logical names; comma/pipe/semicolon-separated = word-boundary match on logical name + exact match on display name. |
| `custom_only` | `boolean` | No | `false` | LIST: only custom entities. |
| `include_intersect` | `boolean` | No | `false` | LIST: include N:N intersect entities. |
| `names` | `string` | No | `""` | LIST: comma-separated logical names. Overrides filter/custom_only. |
| `detail_level` | `string` | No | `"compact"` | DETAIL: 'compact' (default), 'standard', or 'full'. |
| `max_records` | `integer` | No | `100` | LIST: maximum 1-500 entities. Default 100. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Logical name → detail mode. Empty = list mode.",
      "type": "string",
      "default": ""
    },
    "filter": {
      "description": "LIST: keyword filter on entity. DETAIL: single value = prefix match on logical names; comma/pipe/semicolon-separated = word-boundary match on logical name + exact match on display name.",
      "type": "string",
      "default": ""
    },
    "custom_only": {
      "description": "LIST: only custom entities.",
      "type": "boolean",
      "default": false
    },
    "include_intersect": {
      "description": "LIST: include N:N intersect entities.",
      "type": "boolean",
      "default": false
    },
    "names": {
      "description": "LIST: comma-separated logical names. Overrides filter/custom_only.",
      "type": "string",
      "default": ""
    },
    "detail_level": {
      "description": "DETAIL: 'compact' (default), 'standard', or 'full'.",
      "type": "string",
      "default": "compact"
    },
    "max_records": {
      "description": "LIST: maximum 1-500 entities. Default 100.",
      "type": "integer",
      "default": 100
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Discover table logical names and display names before building FetchXML, SQL, or calling other DevKit tools.
- Inspect one table in depth: attributes, required fields, picklist options, lookup targets, primary id/name, and (standard/full) relationships and alternate keys.
- Filter attribute lists in detail mode — a publisher prefix (`devkit_`) or word-boundary fragments (`createdon,modifiedon`) — to keep large tables manageable.
- Fetch clone-ready metadata with `detail_level='full'` before copying a column via `manage_column` (`formula_definition` requires full mode).
- Restrict list mode to custom tables with `custom_only`, or surface N:N intersect tables that are hidden by default with `include_intersect`.

## Notes

- `entity_name` empty = list mode (`max_records` clamped to 1-500, default 100; truncation is explicit — the summary says `5 of 845 entities returned` and `totalMatched` is returned). `entity_name` set = detail mode resolved display-name-first; ambiguity returns the candidates in `[Detail]` `tableMatches`.
- `detail_level` drives payload size: `compact` strips relationships and alternate keys, `standard` strips alternate keys only, `full` adds clone metadata (description, minValue/maxValue, behavior, audit flags, sourceType) — compact/standard output cannot be used for `manage_column` formula cloning.
- Detail filter semantics: a single value is a prefix match on logical attribute names; comma/pipe/semicolon-separated values do a word-boundary match on logical names plus an exact match on display names.
- Dataverse auto-generated auxiliary fields (`_base` for Money, `_date`/`_state` for Rollup) and other virtual fields (`AttributeOf` set) are excluded from attribute lists, except image backing fields; user columns that merely end in `_base`/`_date`/`_state` are kept.
- A detail filter matching zero attributes is still a success — the result includes a `hint` with up to 5 closest attribute suggestions. Read-only; errors follow the `[Error]`/`[Hint]` convention (invalid `detail_level`, not-found or ambiguous `entity_name`).

## Example

```json
{
  "entity_name": "devkit_city",
  "filter": "devkit",
  "detail_level": "standard"
}
```

## Output

- List mode returns `mode=list` with `count`, `totalMatched` (when truncated), and `tables[]` summaries (`logicalName`, `schemaName`, `displayName`, `ownershipType`, `isCustom`, `isActivity`, `isAuditEnabled`); the summary line is prefixed `[Success]`.
- Detail mode returns `mode=detail` with `entityName`, `detailLevel`, and a `table` object — `attributes` (`logicalName`, `schemaName`, `type`, `required`, `isValidForCreate`/`isValidForUpdate`, `displayName`; plus `requiredLevel`, `format`, `options`, `lookupTargets` at standard; description, min/max, behavior, audit flags at full), `primaryIdAttribute`/`primaryNameAttribute`, relationships, and alternate keys per level; a no-match filter adds a `hint`.
- Errors return `IsError=true` with `[Error]`/`[Hint]`: invalid `detail_level` (valid values listed), not-found entity (hint to list tables), ambiguous entity name (candidates in `[Detail]` `tableMatches`).

## Prompt Examples

- "Show me how to use `get_tables` to find the logical names of the attributes on devkit_invoice."
- "Use `get_tables` to list all custom tables in this environment."
- "Check the devkit_city table with `get_tables` and summarize what I should do next."

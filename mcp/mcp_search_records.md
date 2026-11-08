## Summary

| Field | Value |
|---|---|
| Tool name | `search_records` |
| MCP title | `Search records by keyword or check Relevance Search status` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/SearchRecordsTool.cs` |
| Estimated token count | `~976 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Search Dataverse records or inspect Dataverse Search provisioning status.

WHEN TO USE:
- Find records by keywords across one or more searchable tables
- Diagnose whether Dataverse Search and entity indexes are ready
- detail_level='full' → raw API payload saved to {workspace}/.devkit/search_records/ (workspace auto-resolved from MCP roots or server cwd; path returned in the result's filePath); read it with file tools

Read docs://data_operations_guide for search operators, filtering and prerequisites.

RELATED TOOLS:
- execute_fetchxml → deterministic field filters and joins
- get_tables → discover searchable entity logical names
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `"search"` | 'search' (default) or 'status'. |
| `search_term` | `string` | No | `""` | Required for search. 1-100 chars. Operators: + (AND), | (OR), - (NOT), * (wildcard), "phrase", () (group). |
| `entities` | `string` | No | `""` | Comma-separated Display Names or logical names (e.g. 'Account,contact'). Empty = all searchable. |
| `top` | `integer` | No | `50` | Max results to return. 1-100 (default 50). |
| `filter` | `string` | No | `""` | OData filter applied after search. e.g. 'statecode eq 0'. |
| `detail_level` | `string` | No | `"compact"` | DETAIL: 'compact' (default) or 'full' — full writes the raw API payload to {workspace}/.devkit/search_records/ (workspace auto-resolved). |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'search' (default) or 'status'.",
      "type": "string",
      "default": "search"
    },
    "search_term": {
      "description": "Required for search. 1-100 chars. Operators: + (AND), | (OR), - (NOT), * (wildcard), \"phrase\", () (group).",
      "type": "string",
      "default": ""
    },
    "entities": {
      "description": "Comma-separated Display Names or logical names (e.g. 'Account,contact'). Empty = all searchable.",
      "type": "string",
      "default": ""
    },
    "top": {
      "description": "Max results to return. 1-100 (default 50).",
      "type": "integer",
      "default": 50
    },
    "filter": {
      "description": "OData filter applied after search. e.g. 'statecode eq 0'.",
      "type": "string",
      "default": ""
    },
    "detail_level": {
      "description": "DETAIL: 'compact' (default) or 'full' — full writes the raw API payload to {workspace}/.devkit/search_records/ (workspace auto-resolved).",
      "type": "string",
      "default": "compact"
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | The tool description says: read docs://data_operations_guide for search operators, filtering, and prerequisites. |

## When To Use

- Find records by keyword across one or more searchable tables when you do not know the exact record name or which table holds it.
- Narrow a keyword search with an OData filter applied after search, such as `statecode eq 0`.
- Check whether Dataverse Search is provisioned and which entities are indexed (`action='status'`), including index statistics.
- Capture the raw search or status payload to disk (`detail_level='full'`) when you need full per-record attributes or per-entity indexed fields.

## Notes

- `search_term` is required for `action='search'` and capped at 100 characters; supported operators are `+` (AND), `|` (OR), `-` (NOT), `*` (wildcard), `"phrase"`, and `()` grouping — see docs://data_operations_guide. `top` is clamped to 1-100 (default 50).
- `entities` accepts display or logical names resolved display-name-first; an unknown name errors with a `get_tables` hint and an ambiguous display name returns the candidates in `[Detail]` `entityMatches`; empty means all searchable tables.
- `detail_level='full'` writes the raw API payload to `{workspace}/.devkit/search_records/search_YYYYMMDDHHMMSS.json` (or `status_...`) and returns the path in `filePath`; the workspace is auto-resolved from MCP roots or server cwd. In compact mode inline records keep only `id`, `entityName`, `objectTypeCode`, `score`, `name`, and `highlights` — raw attributes live in the full-payload file only.
- Dry-run support: in DryRun mode a full-detail call writes no file (zero disk side effects) and keeps attributes/indexedFields inline instead.
- Zero-result searches are a success (`returnedCount: 0`); `queryContext` may carry spell-altered queries, and `warningList`/`errorList` are surfaced when the search API returns them. Read-only; validation errors follow the `[Error]`/`[Hint]` convention.

## Example

```json
{
  "action": "search",
  "search_term": "devkit",
  "entities": "account,contact",
  "top": 10
}
```

## Output

- Search success returns `action=search` with `returnedCount`, `totalCount`, `records[]` (`id`, `entityName`, `objectTypeCode`, `score`, `name`, `highlights`), `queryContext`, and a summary like `[Success] Found 3 results (9 total) for "devkit" in 13197ms.` — with `Full payload written (see filePath).` appended in full mode.
- Status success returns a `status` object (`status`, `lockboxStatus`, `cmkStatus`, `entityStatusResults` with `primaryNameField` and `entityStatus`) plus `statistics` (`storageSizeInMb`, `documentCount`); the summary reads e.g. `[Success] Search Provisioned | 36 indexed entities | 5 MB, 4703 docs.`
- Errors return `IsError=true` with `[Error]`/`[Hint]`: missing or over-long `search_term`, invalid `action`/`detail_level`, unresolvable or ambiguous `entities`.

## Prompt Examples

- "Show me how to use `search_records` to find an account named Contoso even if I am not sure of the exact name."
- "Use `search_records` to check whether Dataverse Search is provisioned and which entities are indexed."
- "Check for duplicate contacts named Jan with `search_records` and summarize what I should do next."

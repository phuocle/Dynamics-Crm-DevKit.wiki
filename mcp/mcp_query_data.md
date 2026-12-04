## Summary

| Field | Value |
|---|---|
| Tool name | `query_data` |
| MCP title | Query Dataverse records (FetchXML, SQL, or Relevance Search) |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/QueryDataTool.cs` |
| Estimated token count | ~737 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Read-only Dataverse data queries via FetchXML, SQL SELECT, or Dataverse Relevance Search.

MODES:
- 'fetchxml': deterministic FetchXML query (single-page or bounded auto-paging)
- 'sql': Dataverse Web API SQL SELECT subset (JOINs, aggregates, WHERE, ORDER BY; no SELECT *)
- 'search': keyword relevance search across searchable tables (detail_level='full' saves raw payload under .devkit/{envId}/search/)
- 'search_status': diagnose Dataverse Search provisioning and entity index readiness

Read docs://data_operations_guide, docs://instructions_for_sql, or schema://fetchxml before complex queries.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `mode` | `string` | Yes | - | Required: 'fetchxml', 'sql', 'search', or 'search_status'. |
| `query` | `string \| null` | No | `null` | Required for fetchxml (<fetch>...), sql (SELECT ...), or search (1-100 chars keyword query). Omit for search_status. (For fetchxml, do NOT put top, count, page, or paging-cookie attributes inside <fetch>; use max_records and get_all instead.) |
| `max_records` | `integer \| null` | No | `null` | Max rows. Defaults: fetchxml 5000 (1-5000), sql 5000 (1-50000), search 50 (1-100). |
| `get_all` | `boolean \| null` | No | `null` | fetchxml/sql only: true = auto-page until max_records; false (default) = first page only. |
| `entities` | `string \| null` | No | `null` | search only: comma-separated Display Names or logical names (e.g. 'Account,contact'). Empty = all searchable. |
| `filter` | `string \| null` | No | `null` | search only: OData filter applied after search, e.g. 'statecode eq 0'. |
| `detail_level` | `string` | No | - | search/search_status only: 'compact' (default) or 'full' (saves raw API payload under .devkit/{envId}/search/). |
| `export_format` | `string` | No | - | fetchxml/sql export: 'auto' (default, saves JSON to .devkit/{envId}/exports/ when >500 rows), 'none', 'csv', 'json', or 'import_json' (exact syntax for manage_data bulk upsert). |
| `include_id` | `boolean \| null` | No | `null` | fetchxml/sql export: true (default) preserves record GUID (<entity>id) for migration; false omits primary key GUID. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "mode": {
      "description": "Required: 'fetchxml', 'sql', 'search', or 'search_status'.",
      "type": "string",
      "enum": [
        "fetchxml",
        "sql",
        "search",
        "search_status"
      ]
    },
    "query": {
      "description": "Required for fetchxml (<fetch>...), sql (SELECT ...), or search (1-100 chars keyword query). Omit for search_status. (For fetchxml, do NOT put top, count, page, or paging-cookie attributes inside <fetch>; use max_records and get_all instead.)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "max_records": {
      "description": "Max rows. Defaults: fetchxml 5000 (1-5000), sql 5000 (1-50000), search 50 (1-100).",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "get_all": {
      "description": "fetchxml/sql only: true = auto-page until max_records; false (default) = first page only.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "entities": {
      "description": "search only: comma-separated Display Names or logical names (e.g. 'Account,contact'). Empty = all searchable.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "filter": {
      "description": "search only: OData filter applied after search, e.g. 'statecode eq 0'.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "detail_level": {
      "description": "search/search_status only: 'compact' (default) or 'full' (saves raw API payload under .devkit/{envId}/search/).",
      "type": "string",
      "enum": [
        "compact",
        "full"
      ]
    },
    "export_format": {
      "description": "fetchxml/sql export: 'auto' (default, saves JSON to .devkit/{envId}/exports/ when >500 rows), 'none', 'csv', 'json', or 'import_json' (exact syntax for manage_data bulk upsert).",
      "type": "string",
      "enum": [
        "auto",
        "none",
        "csv",
        "json",
        "import_json"
      ]
    },
    "include_id": {
      "description": "fetchxml/sql export: true (default) preserves record GUID (<entity>id) for migration; false omits primary key GUID.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "env": {
      "description": "Optional .env connection group: numeric id (\"1\"), alias (\"prod\"), or \"default\". Omit for startup connection. Call get_context(action='connections') to list groups.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    }
  },
  "required": [
    "mode"
  ]
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | Referenced by tool metadata. Field type formats, FetchXML relationship joins, and search syntax. Read when constructing record values, FetchXML joins, or Dataverse Search queries. |
| `instructions_for_sql` | `docs://instructions_for_sql` | `text/markdown` | Referenced by tool metadata. Rules, supported operators, and T-SQL conversion cheat sheet for query_data(mode='sql'). Read this before writing complex SQL SELECT queries against Dataverse. |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Referenced by tool metadata. Returns the XML schema defining the FetchXML query language. Structure: fetch > entity > attribute, filter, link-entity, order. Note: The query_data(mode='fetchxml') tool description and docs://data_operations_guide provide a curated guide. This schema is for advanced/edge cases. |

## When To Use

Query Dataverse with FetchXML, SQL SELECT or relevance search.

## Notes

- Control FetchXML paging with max_records and get_all. Use search_status to check search availability and index readiness.
- FetchXML and SQL can save result files in the workspace. Use export_format import_json for bulk upsert input or none to suppress an export.

## Example

```json
{
  "mode": "fetchxml",
  "query": "<fetch><entity name=\"account\"><attribute name=\"name\" /></entity></fetch>",
  "max_records": 25,
  "export_format": "none"
}
```

```json
{
  "mode": "search_status"
}
```

## Output

Returns query rows or search results and associated counts or paging details. When exporting, includes information about the saved file.

## Prompt Examples

- "List the first 25 Account names with FetchXML."
- "Check whether Dataverse Search is provisioned."
- "Export the SQL query results to CSV."

## Summary

| Field | Value |
|---|---|
| Tool name | `query_data` |
| MCP title | Query Dataverse records (FetchXML, SQL, or Relevance Search) |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/QueryDataTool.cs` |
| Estimated token count | ~785 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

## MCP Tool Description (Exact)

```text
Read-only Dataverse data queries via FetchXML, SQL SELECT, or Dataverse Relevance Search.

MODES:
- 'fetchxml': deterministic FetchXML query (single-page or bounded auto-paging)
- 'sql': Dataverse Web API SQL SELECT subset (JOINs, aggregates, WHERE, ORDER BY; no SELECT *)
- 'search': keyword relevance search across searchable tables (detail_level='full' saves raw payload under .devkit/{envId}/search/)
- 'search_status': diagnose Dataverse Search provisioning and entity index readiness

Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: fetchxml=fetchxml_query; search=search_syntax
- docs://instructions_for_sql | sections: sql=inspect_schema, column_types, paging_limits, conversion_cheat_sheet
XML schema via resources/read: schema://fetchxml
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

This tool does not require any MCP resources.

## When To Use

Query Dataverse with FetchXML, SQL SELECT or relevance search.

## Notes

- Control FetchXML paging with max_records and get_all. Use search_status to check search availability and index readiness.
- FetchXML and SQL can save result files in the workspace. Use export_format import_json for bulk upsert input or none to suppress an export.
- Instruction guide sections are indexed at the end of the tool description and read with `read_instruction`; both `name` and `section` are required, and the `docs://` guides are not MCP resources.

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

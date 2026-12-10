## Summary

| Field | Value |
|---|---|
| Tool name | `query_data` |
| MCP title | `Query Dataverse records (FetchXML, SQL, or Relevance Search)` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/QueryDataTool.cs` |
| Estimated token count | `~846 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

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
| `query` | `string, null` | No | `null` | Required for fetchxml (<fetch>...), sql (SELECT ...), or search (1-100 chars keyword query). Omit for search_status. (For fetchxml, do NOT put top, count, page, or paging-cookie attributes inside <fetch>; use max_records and get_all instead.) |
| `max_records` | `integer, null` | No | `null` | Max rows. Defaults: fetchxml 5000 (1-5000), sql 5000 (1-50000), search 50 (1-100). |
| `get_all` | `boolean, null` | No | `null` | fetchxml/sql only: true = auto-page until max_records; false (default) = first page only. |
| `entities` | `string, null` | No | `null` | search only: comma-separated Display Names or logical names (e.g. 'Account,contact'). Empty = all searchable. |
| `filter` | `string, null` | No | `null` | search only: OData filter applied after search, e.g. 'statecode eq 0'. |
| `detail_level` | `string` | No | - | search/search_status only: 'compact' (default) or 'full' (saves raw API payload under .devkit/{envId}/search/). |
| `export_format` | `string` | No | - | fetchxml/sql export: 'auto' (default, saves JSON to .devkit/{envId}/exports/ when >500 rows), 'none', 'csv', 'json', or 'import_json' (exact syntax for manage_data bulk upsert). |
| `include_id` | `boolean, null` | No | `null` | fetchxml/sql export: true (default) preserves record GUID (<entity>id) for migration; false omits primary key GUID. |
| `preserve_createdon` | `boolean, null` | No | `null` | fetchxml/sql export (import_json/csv): true maps source 'createdon' to writable 'overriddencreatedon' (ISO 8601 UTC) when the table supports it, while still stripping read-only 'createdon'. Default false. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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
    "preserve_createdon": {
      "description": "fetchxml/sql export (import_json/csv): true maps source 'createdon' to writable 'overriddencreatedon' (ISO 8601 UTC) when the table supports it, while still stripping read-only 'createdon'. Default false.",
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
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Listed in tool description — read via `resources/read` for advanced FetchXML schema syntax (`mode='fetchxml'`). |

## When To Use

- Execute deterministic FetchXML queries (`mode: "fetchxml"`) with single-page or bounded auto-paging (`get_all: true`, up to 5,000 rows).
- Run Dataverse Web API SQL SELECT queries (`mode: "sql"`, supports JOINs, aggregates, WHERE, ORDER BY, up to 50,000 rows with `get_all: true`; `SELECT *` is not allowed).
- Search records by keyword across searchable Dataverse tables (`mode: "search"`) or check Dataverse Search provisioning and entity index status (`mode: "search_status"`).

## Notes

- Read-only and idempotent across all four modes (`fetchxml`, `sql`, `search`, `search_status`).
- For `fetchxml`, do NOT place `top`, `count`, `page`, or `paging-cookie` attributes on `<fetch>` — use `max_records` and `get_all` instead.
- For `fetchxml` and `sql`, `export_format` (`'auto'` default saves JSON to `.devkit/{envId}/exports/` when >500 rows; also `'none'`, `'csv'`, `'json'`, or `'import_json'` ready for `manage_data(resource='bulk', action='upsert')`) controls export output, with `include_id` (default `true`) and `preserve_createdon` (default `false`, maps `createdon` to `overriddencreatedon`).
- For `search` and `search_status`, `detail_level: "full"` saves the raw payload under `.devkit/{envId}/search/`.
- Optional instruction guides via `read_instruction`: `docs://data_operations_guide` (sections: `fetchxml_query`, `search_syntax`) and `docs://instructions_for_sql` (sections: `inspect_schema`, `column_types`, `paging_limits`, `conversion_cheat_sheet`).
- Replaces the former standalone tools `execute_fetchxml`, `execute_sql`, and `search_records`.

## Example

```json
{
  "mode": "sql",
  "query": "SELECT TOP 5 accountid, name, revenue FROM account WHERE statecode = 0 ORDER BY revenue DESC",
  "max_records": 5
}
```

## Output

Returns a structured JSON object with matched rows, row/total counts, paging flags (`moreRecords`), optional export file path (when exported to `.devkit/{envId}/exports/`), or Dataverse Search relevance/index diagnostics, alongside a concise `[Success]` summary.

## Prompt Examples

- "Use `query_data` (`mode='sql'`) to find the top 10 active accounts ordered by annual revenue."
- "Run a FetchXML query with `query_data` (`mode='fetchxml'`) and export the rows in `import_json` format for migration."
- "Check whether Dataverse Search is enabled and indexed for `account` and `contact` using `query_data` (`mode='search_status'`)."

## Summary

| Field | Value |
|---|---|
| Tool name | `query_data` |
| MCP title | `Query Dataverse records (FetchXML, SQL, or Relevance Search)` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/QueryDataTool.cs` |
| Estimated token count | `~839 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Read-only Dataverse queries.
- 'fetchxml': FetchXML with bounded paging (returns continuationToken when more pages exist)
- 'sql': Web API SQL SELECT with JOINs, aggregates, WHERE, ORDER BY. No SELECT *
- 'search': keyword relevance (supports skip, facets, orderby)
- 'suggest': type-ahead record suggestions (separate schema from autocomplete)
- 'autocomplete': query completion string (separate schema from suggest)
- 'search_status': provisioning and index readiness. Configure via manage_admin search_index.
Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: fetchxml_query; search_syntax
- docs://instructions_for_sql | sections: inspect_schema, column_types, paging_limits, conversion_cheat_sheet
XML schema via resources/read: schema://fetchxml
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `mode` | `string` | Yes | - | - |
| `query` | `string | null` | No | `null` | FetchXML (no top/count/page/paging-cookie), SQL SELECT or search keywords (1-100 chars). Omit for search_status. |
| `max_records` | `integer | null` | No | `null` | Default/max: fetchxml 5000/5000, sql 5000/50000, search 50/100 |
| `get_all` | `boolean | null` | No | `null` | fetchxml/sql: page to max_records, default first page |
| `continuation_token` | `string | null` | No | `null` | fetchxml only: opaque continuation_token returned by a previous page (cannot combine with get_all=true) |
| `entities` | `string | null` | No | `null` | search/suggest/autocomplete: CSV display/logical names. Empty: all |
| `filter` | `string | null` | No | `null` | search/suggest/autocomplete: post-search OData |
| `skip` | `integer | null` | No | `null` | search only: number of results to skip for paging (0-1000) |
| `facets` | `string | null` | No | `null` | search only: CSV/semicolon or JSON array of facet fields (e.g. 'address1_city,count:5;industrycode') |
| `orderby` | `string | null` | No | `null` | search/suggest: CSV or JSON array of sort fields (e.g. 'name asc, createdon desc') |
| `fuzzy` | `boolean | null` | No | `null` | suggest/autocomplete: enable fuzzy matching |
| `detail_level` | `string` | No | - | sql: compact (default) strips annotations/etag; full keeps them. search/suggest/autocomplete/search_status: compact default, full saves .devkit/{envId}/search/ |
| `export_format` | `string` | No | - | fetchxml/sql: auto saves JSON above 500 rows or 24 KB to .devkit/{envId}/exports/. import_json for manage_data bulk upsert |
| `include_id` | `boolean | null` | No | `null` | fetchxml/sql export: keep GUID (default true) |
| `preserve_createdon` | `boolean | null` | No | `null` | csv/import_json: map createdon to overriddencreatedon where supported, always strip createdon |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "mode": {
      "type": "string",
      "enum": [
        "fetchxml",
        "sql",
        "search",
        "suggest",
        "autocomplete",
        "search_status"
      ]
    },
    "query": {
      "description": "FetchXML (no top/count/page/paging-cookie), SQL SELECT or search keywords (1-100 chars). Omit for search_status.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "max_records": {
      "description": "Default/max: fetchxml 5000/5000, sql 5000/50000, search 50/100",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "get_all": {
      "description": "fetchxml/sql: page to max_records, default first page",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "continuation_token": {
      "description": "fetchxml only: opaque continuation_token returned by a previous page (cannot combine with get_all=true)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entities": {
      "description": "search/suggest/autocomplete: CSV display/logical names. Empty: all",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "filter": {
      "description": "search/suggest/autocomplete: post-search OData",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "skip": {
      "description": "search only: number of results to skip for paging (0-1000)",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "facets": {
      "description": "search only: CSV/semicolon or JSON array of facet fields (e.g. 'address1_city,count:5;industrycode')",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "orderby": {
      "description": "search/suggest: CSV or JSON array of sort fields (e.g. 'name asc, createdon desc')",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "fuzzy": {
      "description": "suggest/autocomplete: enable fuzzy matching",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "detail_level": {
      "description": "sql: compact (default) strips annotations/etag; full keeps them. search/suggest/autocomplete/search_status: compact default, full saves .devkit/{envId}/search/",
      "type": "string",
      "enum": [
        "compact",
        "full"
      ]
    },
    "export_format": {
      "description": "fetchxml/sql: auto saves JSON above 500 rows or 24 KB to .devkit/{envId}/exports/. import_json for manage_data bulk upsert",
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
      "description": "fetchxml/sql export: keep GUID (default true)",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "preserve_createdon": {
      "description": "csv/import_json: map createdon to overriddencreatedon where supported, always strip createdon",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "env": {
      "description": "Env ID/alias (omit=startup)",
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
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Optional FetchXML XSD reference for advanced FetchXML queries. |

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

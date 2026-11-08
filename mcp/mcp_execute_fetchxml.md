## Summary

| Field | Value |
|---|---|
| Tool name | `execute_fetchxml` |
| MCP title | `Run a FetchXML query` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteFetchXmlTool.cs` |
| Estimated token count | `~308 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Run a FetchXML query in single-page or bounded auto-paging mode.

WHEN TO USE:
- Query Dataverse records with deterministic columns, filters, joins, or aggregates
- Page through a bounded result after validating logical names

For FetchXML joins, operators and paging rules, read docs://data_operations_guide when building a query.

RELATED TOOLS:
- get_tables → discover entity and attribute logical names
- search_records → keyword relevance search
- schema://fetchxml → FetchXML syntax and examples
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `fetchxml` | `string` | No | `""` | FetchXML starting with <fetch>. Lowercase logical names. |
| `max_records` | `integer` | No | `5000` | 1-5000. Default 5000. Use 10-100 for samples. |
| `get_all` | `boolean` | No | `false` | true = auto-page until max_records. false = first page only. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "fetchxml": {
      "description": "FetchXML starting with <fetch>. Lowercase logical names.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "1-5000. Default 5000. Use 10-100 for samples.",
      "type": "integer",
      "default": 5000
    },
    "get_all": {
      "description": "true = auto-page until max_records. false = first page only.",
      "type": "boolean",
      "default": false
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | The exact description directs you to docs://data_operations_guide for FetchXML joins, operators, and paging rules when building a query. |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | The exact description points to schema://fetchxml for FetchXML syntax and examples, and the tool's validation errors also hint at this schema. |

## When To Use

- Pull exact records with deterministic columns, filters, and link-entity joins when keyword search (search_records) is not precise enough.
- Run server-side aggregates (count, sum) grouped by a column to summarize data before pulling rows.
- Validate a query cheaply with `max_records` 10-100 first, then scale up or set `get_all=true` to collect the full bounded result.
- Query linked tables after confirming entity and attribute logical names with get_tables.

## Notes

- The tool owns paging: `top`, `count`, `page`, or `paging-cookie` attributes on `<fetch>` are rejected — express limits via `max_records`/`get_all` and the tool applies page numbers and paging cookies itself.
- `fetchxml` must be one complete, well-formed `<fetch>...</fetch>` document; the outer shell is checked first, then the inner XML is parsed so malformed XML becomes a validation error instead of a raw XmlException.
- `max_records` must be a positive integer and is clamped to 5000 (the Dataverse page limit); with `get_all=true` the tool auto-pages until the cap or the end of the result set, and `hasMore` in the response reports whether more data exists.
- Read-only category (`readonly`); empty results are a success with `totalReturned: 0`.
- Errors return `[Error]` plus `[Hint]`; Dataverse faults (0x80041102 entity not found, 0x80041103 attribute not found, unknown operator) are folded into the hint, usually pointing at get_tables or schema://fetchxml.

## Example

```json
{
  "fetchxml": "<fetch><entity name='account'><attribute name='name'/><attribute name='telephone1'/><filter><condition attribute='statecode' operator='eq' value='0'/></filter><order attribute='name'/></entity></fetch>",
  "max_records": 25,
  "get_all": false
}
```

## Output

Success returns structured `FetchXmlResult` JSON: `totalReturned`, `hasMore`, `entity` (when all records belong to one entity), and `records[]` where each record carries `_entity`/`_id` metadata plus the requested columns as formatted strings; `summary` starts with `[Success]`, e.g. `[Success] 3 records returned (more available).`
Errors return `[Error]` text with a `[Hint]` — for paging attributes on `<fetch>`, malformed XML, or missing `<entity>` — with the raw Dataverse fault detail folded into the hint.

## Prompt Examples

- "Show me how to use `execute_fetchxml` to list active accounts with their telephone number, limited to 10 records."
- "Use `execute_fetchxml` to count open opportunities grouped by their pipeline stage."
- "Check my FetchXML join from contact to account with `execute_fetchxml` and summarize what I should do next."

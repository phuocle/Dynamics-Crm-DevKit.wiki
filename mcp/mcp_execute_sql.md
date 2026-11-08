## Summary

| Field | Value |
|---|---|
| Tool name | `execute_sql` |
| MCP title | `Run a SQL SELECT query` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteSqlTool.cs` |
| Estimated token count | `~392 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Run a SQL SELECT query against Dataverse in single-page or auto-paging mode.

WHEN TO USE:
- Query Dataverse records with the Dataverse Web API SQL subset (JOINs, aggregates, WHERE, ORDER BY)
- Read-only analytical queries, multi-table joins, or summaries after validating logical names

Read docs://instructions_for_sql when composing complex queries, joins, aggregates or paged results.

RELATED TOOLS:
- get_tables → discover entity and attribute logical names before querying
- execute_fetchxml → alternative for FetchXML-specific conditions or deep hierarchies
- execute_webapi → raw REST calls (non-SQL; ?sql= returns guidance to call execute_sql)
- docs://instructions_for_sql → Dataverse SQL syntax rules and conversion cheat sheet
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `sql` | `string` | No | `""` | SQL SELECT query. Lowercase logical names. No SELECT *. |
| `max_records` | `integer` | No | `5000` | 1-50000. Default 5000. Use 10-100 for samples. |
| `get_all` | `boolean` | No | `false` | true = auto-page until max_records. false = first page only. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "sql": {
      "description": "SQL SELECT query. Lowercase logical names. No SELECT *.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "1-50000. Default 5000. Use 10-100 for samples.",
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
| `instructions_for_sql` | `docs://instructions_for_sql` | `text/markdown` | The exact description says to read docs://instructions_for_sql when composing complex queries, and the tool's error hints point to it for the Dataverse SQL conversion cheat sheet. |

## When To Use

- Write analytical SELECT queries with JOINs, aggregates (COUNT with GROUP BY), WHERE, and ORDER BY against the Dataverse Web API SQL subset.
- Join related tables, e.g. contact to account through the parentcustomerid lookup, with column aliases.
- Pull large datasets beyond one page: `get_all=true` follows `@odata.nextLink` up to `max_records` (cap 50000).
- Use TOP n for quick samples — it is unwrapped into `max_records` automatically.

## Notes

- Read-only: only a single SELECT statement is accepted; stacked statements are rejected by a quote-aware semicolon scan, and DML returns an error pointing at manage_record.
- `SELECT *`, `HAVING`, subqueries in WHERE (EXISTS/IN), and OFFSET/FETCH are rejected with rewrite hints; a trailing `;` is stripped automatically.
- The base table in FROM is validated against metadata before any server call; an unknown table returns `[Error] Table '...' was not found.` with a hint to get_tables.
- `max_records` must be 1-50000; the page size is 5000. When the cap is hit, `result_truncated` is `true` and the summary says `truncated at max_records=N`.
- Errors return `[Error]` plus `[Hint]`; server faults (400 etc.) surface through the generic friendly-exception path with Web API status detail.

## Example

```json
{
  "sql": "SELECT c.fullname, a.name AS account_name FROM contact AS c INNER JOIN account AS a ON c.parentcustomerid = a.accountid",
  "max_records": 50,
  "get_all": false
}
```

## Output

Success returns structured `SqlQueryResult` JSON: `row_count`, `max_records`, `get_all`, `result_truncated`, `executed_sql` (after TOP/semicolon normalization), `request_url`, and `rows[]` of raw OData objects (with `@odata.etag` and `@OData.Community.Display.V1.FormattedValue` annotations); `summary` starts with `[Success]`, e.g. `[Success] 5 row(s) returned`.
Errors return `[Error]` text with a `[Hint]` for each unsupported construct (SELECT *, HAVING, subqueries, stacked statements, unknown table).

## Prompt Examples

- "Show me how to use `execute_sql` to join contact and account and list every contact with its parent account name."
- "Use `execute_sql` to count accounts grouped by statecode."
- "Check how many accounts were created in the last 30 days with `execute_sql` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `execute_webapi` |
| MCP title | `Execute a raw Web API request` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteWebApiTool.cs` |
| Estimated token count | `~791 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Raw Dataverse Web API call. url is relative; SDK adds base URL. PUT/PATCH/DELETE destructive — confirm.

WHEN TO USE:
- Read endpoints not covered by a specialized tool, including $metadata. Writes are limited to verified Dataverse row CRUD endpoints. Batch requests, solution imports, and raw write actions are blocked.
- Metadata/system endpoints (forms, views, sitemap, schema, choice, webresource, roles, publish, env vars, deleted records, command bar) are BLOCKED/REDIRECTED at runtime to the dedicated tool named in the error

RELATED TOOLS:
- get_context(action='whoami') → current connection identity (GET WhoAmI is redirected here)
- inspect_metadata(resource='tables') / manage_schema → tables, columns, relationships, choices
- manage_ui → forms, views, charts, model-driven apps & sitemap
- manage_commanding → classic ribbon & modern command bar
- manage_logic → Custom APIs & Power Fx functions
- manage_assets → web resources & SSRS reports
- manage_data → record CRUD, bulk upsert, file/image columns, deleted records, demo data
- manage_admin → security roles, environment variables, publish customizations
- query_data(mode='sql') → SQL SELECT queries; the ?sql= query option is BLOCKED/REDIRECTED to query_data(mode='sql')
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `method` | `string` | No | `"GET"` | GET, POST, PUT, PATCH, or DELETE. Default GET. |
| `url` | `string` | Yes | - | Relative path, e.g. 'accounts', 'contacts(guid)', '$metadata'. Writes require a Dataverse entity set or a single row. SDK adds base URL. Required. |
| `body` | `object` | No | - | Dataverse row fields as a JSON object for POST, PUT, or PATCH. Use the logical column names for the target table. |
| `headers` | `object, string` | No | - | Extra HTTP headers. Accepts a header map or serialized JSON. |
| `include_headers` | `boolean, null` | No | `null` | Include response headers in text output. Default false. |
| `max_response_lines` | `integer, null` | No | `null` | Truncate response body. Use 50 for large outputs ($metadata). Default 200. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "method": {
      "description": "GET, POST, PUT, PATCH, or DELETE. Default GET.",
      "type": "string",
      "default": "GET",
      "enum": [
        "GET",
        "POST",
        "PUT",
        "PATCH",
        "DELETE"
      ]
    },
    "url": {
      "description": "Relative path, e.g. 'accounts', 'contacts(guid)', '$metadata'. Writes require a Dataverse entity set or a single row. SDK adds base URL. Required.",
      "type": "string"
    },
    "body": {
      "type": "object",
      "description": "Dataverse row fields as a JSON object for POST, PUT, or PATCH. Use the logical column names for the target table.",
      "properties": {
        "name": {
          "description": "Example field. The value type depends on table metadata."
        },
        "description": {
          "description": "Example description field."
        },
        "@odata.type": {
          "type": "string",
          "description": "Optional OData type annotation."
        }
      },
      "additionalProperties": true
    },
    "headers": {
      "type": [
        "object",
        "string"
      ],
      "description": "Extra HTTP headers. Accepts a header map or serialized JSON.",
      "properties": {
        "Prefer": {
          "type": "string",
          "description": "OData preference, for example return=representation."
        },
        "If-Match": {
          "type": "string",
          "description": "ETag precondition for an update or delete."
        },
        "If-None-Match": {
          "type": "string",
          "description": "ETag precondition for a conditional request."
        }
      },
      "additionalProperties": true
    },
    "include_headers": {
      "description": "Include response headers in text output. Default false.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "max_response_lines": {
      "description": "Truncate response body. Use 50 for large outputs ($metadata). Default 200.",
      "type": [
        "integer",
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
    "url"
  ]
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Call Dataverse Web API GET endpoints not covered by a dedicated tool, such as `$metadata` or ad-hoc OData queries with `$select`, `$filter`, and `$expand`.
- Perform verified single-row CRUD (`POST`, `PUT`, `PATCH`, `DELETE`) against a Dataverse entity set or row key when a specialized tool does not fit.
- Inspect HTTP status codes and response headers with `include_headers: true` when diagnosing Web API integrations.

## Notes

- `url` must be a relative Dataverse Web API path (for example `accounts?$top=3` or `$metadata`); absolute URLs, `$batch` requests, method/URL override headers, and `?sql=` queries are rejected.
- Destructive and mutating calls (`POST`, `PUT`, `PATCH`, `DELETE`) are restricted to verified Dataverse row CRUD endpoints; `DELETE` requests interactive MCP Elicitation confirmation. Dry-run mode returns a `[DryRun]` preview for non-GET calls without executing.
- Metadata, schema, UI, security, solution, publish, file/image column (`/$value` and block-protocol actions), automation, and system endpoints are blocked or redirected at runtime with a `[Hint]` naming the dedicated consolidated tool (`get_context`, `inspect_metadata`, `query_data`, `manage_schema`, `manage_ui`, `manage_commanding`, `manage_logic`, `manage_assets`, `manage_data`, `manage_admin`).
- Response bodies are truncated to `max_response_lines` (default `200`) and 20,000 characters. `$metadata` automatically sends `Accept: application/xml`.
- Pass `env` to target a configured `.env` connection group ID or alias when multiple environments are configured.

## Example

```json
{
  "method": "GET",
  "url": "accounts?$select=name,revenue&$top=3",
  "include_headers": false
}
```

## Output

Returns a structured `WebApiResult` (`method`, `url`, `statusCode`, `statusText`, `isSuccess`, `responseBody`) with a `[Success]` text summary showing the HTTP method, relative URL, status line, optional `[Response Headers]`, and `[Response Body]`. Blocked/redirected calls return `[Error]` + `[Hint]` naming the dedicated tool; dry-run non-GET calls return a `[DryRun]` preview with `statusText: "Not executed"`.

## Prompt Examples

- "Show me how to use `execute_webapi` to fetch the first 50 lines of Dataverse `$metadata`."
- "Use `execute_webapi` to run a GET query on `accounts?$select=name,accountnumber&$top=5` and include the response headers."
- "Check why my request to `savedqueries` was redirected by `execute_webapi` and summarize which dedicated tool I should use instead."

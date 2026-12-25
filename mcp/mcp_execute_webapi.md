## Summary

| Field | Value |
|---|---|
| Tool name | `execute_webapi` |
| MCP title | `Execute a raw Web API request` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteWebApiTool.cs` |
| Estimated token count | `~572 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Dataverse Web API fallback. GET includes $metadata. Relative URLs. Confirm destructive PUT/PATCH/DELETE.
Writes only to verified row CRUD endpoints or POST <entitySet>/Microsoft.Dynamics.CRM.OnExternalCreated|OnExternalUpdated|OnExternalDeleted. No $batch, imports or other raw actions.
Metadata/system routes redirect to dedicated tools. WhoAmI: get_context. asyncoperations: inspect_diagnostics. workflows: inspect_automation. SQL: query_data(mode='sql'), never ?sql=.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `method` | `string` | No | `"GET"` | - |
| `url` | `string` | Yes | - | Relative path, e.g. accounts, contacts(guid), $metadata. SDK supplies base URL. |
| `body` | `object` | No | - | JSON object for POST/PUT/PATCH, or {"Target":{"@odata.type":"Microsoft.Dynamics.CRM.<virtual_table>",...}} for virtual table events. |
| `headers` | `object | string` | No | - | Extra HTTP headers (object or JSON string) |
| `include_headers` | `boolean | null` | No | `null` | In text output |
| `max_response_lines` | `integer | null` | No | `null` | Default 200, 20,000 chars max. Use 50 for $metadata. |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "method": {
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
      "description": "Relative path, e.g. accounts, contacts(guid), $metadata. SDK supplies base URL.",
      "type": "string"
    },
    "body": {
      "type": "object",
      "properties": {
        "name": {
          "description": "Field"
        },
        "description": {
          "description": "Field"
        },
        "@odata.type": {
          "type": "string"
        },
        "Target": {
          "type": "object",
          "properties": {
            "@odata.type": {
              "type": "string",
              "description": "Microsoft.Dynamics.CRM.<virtual_table>"
            },
            "odata_type": {
              "type": "string",
              "description": "Alias for @odata.type"
            }
          },
          "additionalProperties": true,
          "description": "Virtual table event payload"
        }
      },
      "additionalProperties": true,
      "description": "JSON object for POST/PUT/PATCH, or {\"Target\":{\"@odata.type\":\"Microsoft.Dynamics.CRM.<virtual_table>\",...}} for virtual table events."
    },
    "headers": {
      "type": [
        "object",
        "string"
      ],
      "properties": {
        "Prefer": {
          "type": "string"
        },
        "If-Match": {
          "type": "string"
        },
        "If-None-Match": {
          "type": "string"
        }
      },
      "additionalProperties": true,
      "description": "Extra HTTP headers (object or JSON string)"
    },
    "include_headers": {
      "description": "In text output",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "max_response_lines": {
      "description": "Default 200, 20,000 chars max. Use 50 for $metadata.",
      "type": [
        "integer",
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
    "url"
  ]
}
```

## Related MCP Resources

This tool does not require any MCP resources.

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

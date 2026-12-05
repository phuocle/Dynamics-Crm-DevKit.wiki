## Summary

| Field | Value |
|---|---|
| Tool name | `execute_webapi` |
| MCP title | Execute a raw Web API request |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteWebApiTool.cs` |
| Estimated token count | ~877 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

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
| `headers` | `object \| string` | No | - | Extra HTTP headers. Accepts a header map or serialized JSON. |
| `include_headers` | `boolean \| null` | No | `null` | Include response headers in text output. Default false. |
| `max_response_lines` | `integer \| null` | No | `null` | Truncate response body. Use 50 for large outputs ($metadata). Default 200. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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

This tool does not require any MCP resources.

## When To Use

Read a Dataverse Web API endpoint that has no specialized tool, or perform supported row CRUD.

## Notes

- Use a relative URL and pass the request body as a JSON object. The gateway redirects covered endpoints and blocks batch requests, raw write actions, and protected system mutations.
- Use explicit user approval for destructive requests. HTTP DELETE on a supported row endpoint invokes the interactive form policy. Dry-run prevents non-GET requests from being sent.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.

## Example

```json
{
  "method": "GET",
  "url": "accounts?$select=name&$top=3"
}
```

## Output

Structured output includes method, URL, status code, success, response body and optional response headers.

## Prompt Examples

- "Read three account names with the Web API."
- "Inspect the Web API metadata endpoint."
- "Explain which specialized tool handles a blocked EntityDefinitions request."

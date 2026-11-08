## Summary

| Field | Value |
|---|---|
| Tool name | `execute_webapi` |
| MCP title | `Execute a raw Web API request` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ExecuteWebApiTool.cs` |
| Estimated token count | `~538 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Raw Dataverse Web API call. url is relative; SDK adds base URL. PUT/PATCH/DELETE destructive — confirm.

WHEN TO USE:
- Endpoints not covered by a specialized tool ($metadata, custom actions, one-off data CRUD)
- Metadata/system endpoints (forms, views, sitemap, schema, choice, webresource, roles, publish, env vars, deleted records, command bar) are BLOCKED/REDIRECTED at runtime to the dedicated tool named in the error

RELATED TOOLS:
- whoami → current connection identity (GET WhoAmI is redirected here)
- get_tables / manage_table / manage_column / manage_relationship → schema
- manage_choice → option sets
- manage_form / manage_view / manage_app → UI; sitemap via manage_app
- manage_environment_variable / manage_webresource / manage_role → config
- manage_command → command bar
- manage_record_file → file/image column data
- manage_deleted_records → restore
- execute_sql → SQL SELECT queries; the ?sql= query option is BLOCKED/REDIRECTED to execute_sql
- publish_customizations → publish after metadata changes
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `method` | `string` | No | `"GET"` | GET, POST, PUT, PATCH, or DELETE. Default GET. |
| `url` | `string` | No | `""` | Relative path, e.g. 'accounts', 'contacts(guid)', '$metadata'. SDK adds base URL. Required. |
| `body` | `string` | No | `""` | JSON body for POST/PUT/PATCH. Default empty (no body). |
| `headers` | `string` | No | `""` | Extra headers as JSON object, e.g. '{"Prefer":"return=representation"}'. Default empty. |
| `include_headers` | `boolean` | No | `false` | Include response headers in text output. Default false. |
| `max_response_lines` | `integer` | No | `200` | Truncate response body. Use 50 for large outputs ($metadata). Default 200. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "method": {
      "description": "GET, POST, PUT, PATCH, or DELETE. Default GET.",
      "type": "string",
      "default": "GET"
    },
    "url": {
      "description": "Relative path, e.g. 'accounts', 'contacts(guid)', '$metadata'. SDK adds base URL. Required.",
      "type": "string",
      "default": ""
    },
    "body": {
      "description": "JSON body for POST/PUT/PATCH. Default empty (no body).",
      "type": "string",
      "default": ""
    },
    "headers": {
      "description": "Extra headers as JSON object, e.g. '{\"Prefer\":\"return=representation\"}'. Default empty.",
      "type": "string",
      "default": ""
    },
    "include_headers": {
      "description": "Include response headers in text output. Default false.",
      "type": "boolean",
      "default": false
    },
    "max_response_lines": {
      "description": "Truncate response body. Use 50 for large outputs ($metadata). Default 200.",
      "type": "integer",
      "default": 200
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Call Dataverse Web API endpoints that no dedicated tool covers, such as `$metadata`, bound/unbound custom actions and functions, or one-off record CRUD.
- Run an arbitrary GET with OData `$select`/`$filter`/`$expand` when search_records, execute_sql, or execute_fetchxml does not fit the shape you need.
- POST a one-off SDK-style action (for example a bound `WinOpportunity`-style request) directly against the organization endpoint.
- Probe response headers and status codes of an endpoint with `include_headers=true` when debugging an integration.

## Notes

- `url` must be relative — the SDK adds the organization base URL; absolute URLs are rejected.
- Destructive: POST/PUT/PATCH/DELETE change data. Confirm with the user before destructive calls; dry-run mode returns a `[DryRun]` "Would execute ..." preview for any non-GET without sending it.
- Guard rails: metadata/system endpoints (forms, views, sitemap, appmodule, entity/attribute/option-set definitions, web resources, roles, publish, environment variables, deleted-record restore, command bar, plugin/workflow/solution endpoints) are BLOCKED or REDIRECTED at runtime — the `[Error]`/`[Hint]` names the dedicated tool to use instead. `GET whoami` redirects to `whoami`; `?sql=` redirects to `execute_sql`; file/image column endpoints (`/$value`, block-protocol actions, binary single-column uploads) redirect to `manage_record_file`.
- The response body is truncated to `max_response_lines` (default 200) and 20,000 characters, with a truncation note; set `include_headers=true` to dump response headers.
- A `$metadata` GET is fetched raw with `Accept: application/xml` automatically applied.

## Example

```json
{
  "method": "GET",
  "url": "accounts?$select=name,revenue&$top=3",
  "include_headers": false
}
```

## Output

Success returns a structured `WebApiResult` with `method`, `url`, `statusCode`, `statusText`, `isSuccess`, and the (possibly truncated) `responseBody`; the text summary echoes `METHOD url`, `Status: 200 OK`, an optional `[Response Headers]` block, and the `[Response Body]`, prefixed `[Success]`. Blocked or redirected endpoints return `[Error]` with a `[Hint]` naming the dedicated tool; dry-run for non-GET returns a `[DryRun]` preview with `statusText: "Not executed"`.

## Prompt Examples

- "Show me how to use `execute_webapi` to call a custom action with a JSON payload."
- "Use `execute_webapi` to fetch $metadata and show me the first 50 lines."
- "Check why my GET on savedqueries( ) was rejected by `execute_webapi` and summarize what I should do next."

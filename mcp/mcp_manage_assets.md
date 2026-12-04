## Summary

| Field | Value |
|---|---|
| Tool name | `manage_assets` |
| MCP title | Manage Dataverse web resources and SSRS reports |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAssetsTool.cs` |
| Estimated token count | ~880 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Manage file-backed Dataverse assets: Web Resources (JS, HTML, CSS, XML, PNG, JPG, GIF, XAP, XSL, ICO, SVG, RESX) and SSRS Reports (including local RDL dataset authoring).

RESOURCES & ACTIONS:
- 'webresource': list | detail | create | update | delete (read docs://instructions_for_manage_webresource)
- 'report': list | detail | create | download | update | add_dataset | update_dataset (read docs://instructions_for_manage_report & docs://instructions_for_views)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'webresource' or 'report'. |
| `action` | `string` | No | - | Action: webresource='list'\|'detail'\|'create'\|'update'\|'delete'; report='list'\|'detail'\|'create'\|'download'\|'update'\|'add_dataset'\|'update_dataset'. |
| `id` | `string \| null` | No | `null` | Target selector: web_resource_id (GUID/Display/unique name) or report_id (GUID, name, or .rdl filename). |
| `name` | `string \| null` | No | `null` | webresource: unique name (create) or contains filter (list); report: new report name (create) or name_filter (list). |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Resource-specific JSON object. webresource: {display_name, description, file_path, type, type_filter, max_records, include_content}. report: {file_path, description, language, name_filter, max_records, dataset_name, fetchxml, entity_name, output_folder, prefilter}. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'webresource' or 'report'.",
      "type": "string",
      "enum": [
        "webresource",
        "report"
      ]
    },
    "action": {
      "description": "Action: webresource='list'|'detail'|'create'|'update'|'delete'; report='list'|'detail'|'create'|'download'|'update'|'add_dataset'|'update_dataset'.",
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "delete",
        "download",
        "add_dataset",
        "update_dataset"
      ]
    },
    "id": {
      "description": "Target selector: web_resource_id (GUID/Display/unique name) or report_id (GUID, name, or .rdl filename).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "webresource: unique name (create) or contains filter (list); report: new report name (create) or name_filter (list).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Resource-specific JSON object. webresource: {display_name, description, file_path, type, type_filter, max_records, include_content}. report: {file_path, description, language, name_filter, max_records, dataset_name, fetchxml, entity_name, output_folder, prefilter}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "display_name": {
          "type": "string",
          "description": "webresource. Display label."
        },
        "description": {
          "type": "string",
          "description": "Web resource or report description."
        },
        "file_path": {
          "type": "string",
          "description": "Local source file path for the web resource or report."
        },
        "type": {
          "type": "string",
          "description": "webresource. Type such as js, html, css, xml, png, or svg."
        },
        "type_filter": {
          "type": "string",
          "description": "webresource list. Filter by resource type."
        },
        "max_records": {
          "type": "integer",
          "description": "List result limit.",
          "default": 50
        },
        "include_content": {
          "type": "boolean",
          "description": "webresource detail. Include the stored content.",
          "default": false
        },
        "language": {
          "type": "string",
          "description": "report update. Report language."
        },
        "name_filter": {
          "type": "string",
          "description": "report list. Filter by name."
        },
        "dataset_name": {
          "type": "string",
          "description": "report. Name of the RDL dataset."
        },
        "fetchxml": {
          "type": "string",
          "description": "report. FetchXML for the dataset."
        },
        "entity_name": {
          "type": "string",
          "description": "report. Table logical name for the dataset."
        },
        "output_folder": {
          "type": "string",
          "description": "report. Local output folder."
        },
        "prefilter": {
          "type": "boolean",
          "description": "report. Enable Dataverse prefiltering for the dataset.",
          "default": true
        }
      }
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
    "resource"
  ]
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `instructions_for_manage_report` | `docs://instructions_for_manage_report` | `text/markdown` | Referenced by tool metadata. Local RDL and dataset workflows, FetchXML support, and Dataverse report deployment for manage_assets(resource='report'). |
| `instructions_for_manage_webresource` | `docs://instructions_for_manage_webresource` | `text/markdown` | Referenced by tool metadata. Create, update, and delete payload examples for manage_assets(resource='webresource'). |
| `layoutxml_instructions` | `docs://instructions_for_views` | `text/markdown` | Referenced by tool metadata. Rules and best practices for modifying Dataverse view definitions. Read this before creating or modifying views via manage_ui(resource='view'). |

## When To Use

Browse, deploy and retrieve web resources and SSRS reports, or edit datasets in a local RDL.

## Notes

- Use the top-level id or name selectors and the guide’s action-specific payload. Path arguments refer to files available to the MCP server.
- Web resource deletion follows the Elicitation policy. Report add_dataset and update_dataset edit a local RDL.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.

## Example

```json
{
  "resource": "webresource",
  "action": "list",
  "name": "review.js",
  "payload": {
    "max_records": 10
  }
}
```

```json
{
  "resource": "report",
  "action": "list"
}
```

## Output

Returns web resource or report records and action results. File operations can return local paths, including contentPath for requested web resource content.

## Prompt Examples

- "List JavaScript web resources matching review.js."
- "Find the latest version of the Account SSRS report."
- "Update the FetchXML dataset in my local RDL."

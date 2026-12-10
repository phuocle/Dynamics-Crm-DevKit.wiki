## Summary

| Field | Value |
|---|---|
| Tool name | `manage_assets` |
| MCP title | `Manage Dataverse web resources and SSRS reports` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAssetsTool.cs` |
| Estimated token count | `~908 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage file-backed Dataverse assets: Web Resources (JS, HTML, CSS, XML, PNG, JPG, GIF, XAP, XSL, ICO, SVG, RESX) and SSRS Reports (including local RDL dataset authoring).

RESOURCES & ACTIONS:
- 'webresource': list | detail | create | update | delete | undo
- 'report': list | detail | create | download | update | delete | undo | add_dataset | update_dataset

Optional read_instruction (name | sections):
- docs://instructions_for_manage_webresource | sections: list/detail=list_detail; create, update, delete
- docs://instructions_for_manage_report | sections: actions; local_files, update_language, local_datasets
- docs://instructions_for_views | sections: add_dataset=fetchxml_query
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'webresource' or 'report'. |
| `action` | `string` | No | - | Action: webresource='list'\|'detail'\|'create'\|'update'\|'delete'\|'undo'; report='list'\|'detail'\|'create'\|'download'\|'update'\|'delete'\|'undo'\|'add_dataset'\|'update_dataset'. |
| `id` | `string, null` | No | `null` | Target selector: web_resource_id (GUID/Display/unique name) or report_id (GUID, name, or .rdl filename). |
| `name` | `string, null` | No | `null` | webresource: unique name (create) or contains filter (list); report: new report name (create) or name_filter (list). |
| `solution_name` | `string, null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Resource-specific JSON object. webresource: {display_name, description, file_path, type, type_filter, max_records, include_content, backup_path}. report: {file_path, description, language, name_filter, max_records, dataset_name, fetchxml, entity_name, output_folder, prefilter, backup_path}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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
      "description": "Action: webresource='list'|'detail'|'create'|'update'|'delete'|'undo'; report='list'|'detail'|'create'|'download'|'update'|'delete'|'undo'|'add_dataset'|'update_dataset'.",
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "delete",
        "undo",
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
      "description": "Resource-specific JSON object. webresource: {display_name, description, file_path, type, type_filter, max_records, include_content, backup_path}. report: {file_path, description, language, name_filter, max_records, dataset_name, fetchxml, entity_name, output_folder, prefilter, backup_path}.",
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
        },
        "backup_path": {
          "type": "string",
          "description": "webresource or report undo. Path to the Envelope v2 .meta.json (or companion content) backup file."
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
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Inferred from source — reference when authoring FetchXML datasets for SSRS report `add_dataset` / `update_dataset`. |

## When To Use

- List, inspect, create, update, delete, or undo Dataverse Web Resources (JS, HTML, CSS, XML, PNG, JPG, GIF, XAP, XSL, ICO, SVG, RESX) with automatic base64 encoding, solution assignment, and publishing (`resource: "webresource"`).
- List, inspect, create, download, update, delete, or undo Dataverse SSRS Reports (`.rdl`), and author or update FetchXML datasets in local `.rdl` files (`resource: "report"`).

## Notes

- Both `webresource` and `report` save Envelope v2 backups before destructive deletes and support `action: "undo"` with `payload.backup_path`.
- Destructive deletes enforce customizable checks and interactive MCP Elicitation confirmation; dry-run mode blocks mutations.
- For `webresource`, `detail` accepts `payload.include_content: true` to save/return content; `create`/`update` read local files from `payload.file_path`.
- For `report`, `add_dataset` and `update_dataset` operate on local `.rdl` files (`payload.file_path`, `payload.dataset_name`, `payload.fetchxml`, `payload.entity_name`, `payload.prefilter`).
- Optional instruction guides via `read_instruction`: `docs://instructions_for_manage_webresource` (sections: `list_detail`, `create`, `update`, `delete`), `docs://instructions_for_manage_report` (sections: `actions`, `local_files`, `update_language`, `local_datasets`), and `docs://instructions_for_views` (`fetchxml_query`).
- Replaces the former standalone tools `manage_webresource` and `manage_report`.

## Example

```json
{
  "resource": "webresource",
  "action": "list",
  "name": "contoso_/",
  "payload": {
    "type_filter": "js",
    "max_records": 25
  }
}
```

## Output

Returns a structured JSON object with web resource or report lists, detail metadata (including downloaded file paths or backup paths), dataset update summaries, or delete/undo confirmations, prefixed with `[Success]`, `[DryRun]`, or `[Error]`.

## Prompt Examples

- "Use `manage_assets` to list all JavaScript web resources starting with `contoso_/` in solution `ContosoCore`."
- "Upload my updated local file `entities/account.js` to web resource `contoso_/entities/account.js` using `manage_assets`."
- "Download the `Account Summary` SSRS report with `manage_assets` (`resource='report'`) and add a new FetchXML dataset to the local `.rdl` file."

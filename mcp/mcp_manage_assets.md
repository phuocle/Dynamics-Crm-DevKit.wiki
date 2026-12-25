## Summary

| Field | Value |
|---|---|
| Tool name | `manage_assets` |
| MCP title | `Manage Dataverse web resources, SSRS reports, and Word/Excel document templates` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAssetsTool.cs` |
| Estimated token count | `~1613 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Manage Dataverse web resources, SSRS reports (including local RDL datasets), and Word/Excel document templates.
- 'webresource': list | detail | create | update | delete | undo
- 'report': list | detail | create (local .rdl file only) | download | update | delete | undo | list_datasets | validate_dataset | add_dataset | update_dataset | delete_dataset (dataset actions are local .rdl only)
- 'document_template': list | detail | download | inspect | generate | validate | create (live) | update | delete | undo | activate | deactivate | share | unshare (requires payload.scope='organization'|'personal'; share/unshare are personal-only; solution_name is blocked)
Note: report create and dataset actions operate on local .rdl files only; creating a live report in Dataverse requires CLI 'devkit report --type upload --create'.
Optional read_instruction (name | sections):
- docs://instructions_for_manage_webresource | sections: list_detail; create, update, delete
- docs://instructions_for_manage_report | sections: actions; local_files, update_language, local_datasets
- docs://instructions_for_manage_document_template | sections: actions, local_files, word, excel
- docs://instructions_for_views | sections: add_dataset=fetchxml_query
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `id` | `string | null` | No | `null` | Web resource GUID/display/unique name, report GUID/name/.rdl filename, or document_template GUID |
| `name` | `string | null` | No | `null` | Create/update name (webresource: unique) or list substring |
| `solution_name` | `string | null` | No | `null` | Unmanaged solution Display or unique name (not used for document_template). |
| `payload` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "webresource",
        "report",
        "document_template"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "delete",
        "undo",
        "download",
        "inspect",
        "generate",
        "validate",
        "list_datasets",
        "validate_dataset",
        "add_dataset",
        "update_dataset",
        "delete_dataset",
        "activate",
        "deactivate",
        "share",
        "unshare"
      ]
    },
    "id": {
      "description": "Web resource GUID/display/unique name, report GUID/name/.rdl filename, or document_template GUID",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Create/update name (webresource: unique) or list substring",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name (not used for document_template).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "display_name": {
          "type": "string",
          "description": "webresource"
        },
        "description": {
          "type": "string"
        },
        "file_path": {
          "type": "string",
          "description": "Local source or template file path"
        },
        "type": {
          "type": "string",
          "description": "webresource",
          "enum": [
            "html",
            "css",
            "js",
            "xml",
            "png",
            "jpg",
            "gif",
            "xap",
            "xsl",
            "ico",
            "svg",
            "resx"
          ]
        },
        "type_filter": {
          "type": "string",
          "description": "webresource list",
          "enum": [
            "html",
            "css",
            "js",
            "xml",
            "png",
            "jpg",
            "gif",
            "xap",
            "xsl",
            "ico",
            "svg",
            "resx"
          ]
        },
        "max_records": {
          "type": "integer",
          "description": "Max records (default 50; document_template 1-200)",
          "default": 50
        },
        "include_content": {
          "type": "boolean",
          "description": "webresource detail",
          "default": false
        },
        "include_managed": {
          "type": "boolean",
          "description": "webresource list",
          "default": false
        },
        "language": {
          "type": "string",
          "description": "report"
        },
        "name_filter": {
          "type": "string",
          "description": "report"
        },
        "dataset_name": {
          "type": "string",
          "description": "report: RDL dataset"
        },
        "fetchxml": {
          "type": "string",
          "description": "report dataset"
        },
        "entity_name": {
          "type": "string",
          "description": "report dataset or document_template table logical name"
        },
        "output_folder": {
          "type": "string",
          "description": "report: local"
        },
        "prefilter": {
          "type": "boolean",
          "description": "report",
          "default": true
        },
        "force": {
          "type": "boolean",
          "description": "report delete_dataset: delete even if referenced",
          "default": false
        },
        "visibility": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "report update: reports_area|form|list or 1|2|3"
        },
        "related_entities": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "report update: table logical names"
        },
        "parent_report": {
          "type": "string",
          "description": "report update: parent report GUID, name, or filename ('' or 'none' to clear)"
        },
        "categories": {
          "type": "array",
          "items": {
            "type": [
              "integer",
              "string"
            ]
          },
          "description": "report update: category codes 1-4 or standard names (omit/null keeps existing; [] clears)"
        },
        "category_codes": {
          "type": "array",
          "items": {
            "type": [
              "integer",
              "string"
            ]
          },
          "description": "report update: alias for categories (1-4)"
        },
        "user_id": {
          "type": "string",
          "description": "document_template share/unshare (personal): systemuser GUID"
        },
        "team_id": {
          "type": "string",
          "description": "document_template share/unshare (personal): team GUID"
        },
        "access_rights": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "Read",
              "Write",
              "Delete",
              "Append",
              "AppendTo",
              "Assign",
              "Share"
            ]
          },
          "description": "document_template share (personal): default ['Read']"
        },
        "replace": {
          "type": "boolean",
          "description": "document_template share (personal): true replaces direct rights instead of merging",
          "default": false
        },
        "backup_path": {
          "type": "string",
          "description": "undo: v2 .meta.json (document_template requires .meta.json only; webresource/report also accept companion)"
        },
        "publish": {
          "type": "boolean",
          "description": "webresource batch: false then manage_admin publish once",
          "default": true
        },
        "scope": {
          "type": "string",
          "description": "document_template: required scope",
          "enum": [
            "organization",
            "personal"
          ]
        },
        "document_type": {
          "type": "string",
          "description": "document_template: Word (.docx) or Excel (.xlsx)",
          "enum": [
            "word",
            "excel"
          ]
        },
        "language_code": {
          "type": "integer",
          "description": "document_template: provisioned LCID integer (e.g. 1033)",
          "minimum": 1
        },
        "mode": {
          "type": "string",
          "description": "document_template generate: blank seed or compose layout",
          "enum": [
            "blank",
            "compose"
          ]
        },
        "input_sha256": {
          "type": "string",
          "description": "document_template generate(compose): SHA-256 from inspect"
        },
        "seed_path": {
          "type": "string",
          "description": "document_template generate: native seed file path"
        },
        "source_path": {
          "type": "string",
          "description": "document_template validate/create/update: explicit .source.json manifest path"
        },
        "source_host": {
          "type": "string",
          "description": "document_template: bare Dataverse host for UI-downloaded template"
        },
        "view_id": {
          "type": "string",
          "description": "document_template excel generate: savedquery/userquery GUID"
        },
        "is_personal_view": {
          "type": "boolean",
          "description": "document_template excel generate: true for userquery, false for savedquery",
          "default": false
        },
        "columns": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "document_template generate: ordered column logical names"
        },
        "relationships": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "document_template word generate: 1:N or N:1 relationship schema names"
        },
        "mappings": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "anchor": {
                "type": "string",
                "description": "Anchor ID from inspect"
              },
              "field": {
                "type": "string",
                "description": "Column logical name"
              },
              "relationship": {
                "type": "string",
                "description": "Optional Word relationship schema name"
              },
              "repeat_group": {
                "type": "string",
                "description": "Optional Word 1:N repeating row group ID from inspect"
              }
            },
            "additionalProperties": true
          },
          "description": "document_template compose mappings ({anchor,field,relationship?,repeat_group?})"
        }
      }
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
    "resource"
  ]
}
```

## Related MCP Resources

This tool does not require any MCP resources.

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

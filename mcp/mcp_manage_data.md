## Summary

| Field | Value |
|---|---|
| Tool name | `manage_data` |
| MCP title | `Manage Dataverse records, bulk upserts and deletes, record files, deleted records, and demo data` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageDataTool.cs` |
| Estimated token count | `~2067 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage Dataverse runtime data: single-record CRUD/associations/solutions/sharing, parallel bulk upsert, synchronous bulk delete (up to 100 explicit GUIDs), asynchronous BulkDelete jobs for large or filtered sets, file/image columns, soft-deleted records (Recycle Bin), and realistic demo data.

RESOURCES & ACTIONS:
- 'record': create | read | update | delete (supports payload.partition_id for Elastic Tables) | set_state | associate | disassociate | add_to_solution | remove_from_solution | list_solutions | add_solution_component | share | unshare | remove_from_access_team | remove_from_queue
- 'bulk': upsert (default) — parallel create/update/upsert by GUID or alternate key (up to 5,000 rows). delete — synchronous row-version checked transactions for standard tables or DeleteMultiple for Elastic Tables (optional payload.partition_id), up to 100 explicit GUIDs. delete_job (alias async_delete) — preview or submit a confirmed native asynchronous BulkDeleteRequest for large or filtered sets without sending record GUID arrays. delete_job_status — read job progress and counts.
- 'file': info | upload | download | delete — Dataverse file and image columns
- 'deleted': list (default) | detail | undo | status | turn | empty (org-wide EmptyRecycleBin, SysAdmin + 2FA) — Recycle Bin / soft-deleted records
- 'demo': generate (default) — generate realistic demo records with date distribution

Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: record share=record_share; record fields=field_formats; bulk upsert=bulk_upsert; bulk delete=bulk_delete; bulk delete job=bulk_delete_job
For read-only queries, use query_data.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'record', 'bulk', 'file', 'deleted', or 'demo'. |
| `action` | `string` | No | - | Actions by resource<br>- record — create, read, update, delete, associate, disassociate, share, unshare, set_state, add_to_solution, remove_from_solution, list_solutions, add_solution_component, remove_from_access_team, remove_from_queue<br>- bulk — upsert (default), delete, delete_job (alias async_delete), delete_job_status<br>- file — info, upload, download, delete<br>- deleted — list (default), detail, undo, status, turn, empty<br>- demo — generate (default) |
| `entity_name` | `string, null` | No | `null` | Table display or logical name. For bulk delete_job and async_delete, supply the exact table logical name here. |
| `record_id` | `string, null` | No | `null` | Record GUID for record and file actions or deleted detail. For bulk delete_job_status, supply the job GUID here. |
| `solution_name` | `string, null` | No | `null` | Unmanaged solution Display or unique name (for record solution actions). |
| `payload` | `object` | No | - | Options for the selected resource and action. Pass a field object in fields_json. For bulk upsert, choose inline rows in records_json or a local JSON or CSV file in records_file_path. For record sharing, provide either user_id or team_id. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'record', 'bulk', 'file', 'deleted', or 'demo'.",
      "type": "string",
      "enum": [
        "record",
        "bulk",
        "file",
        "deleted",
        "demo"
      ]
    },
    "action": {
      "description": "Actions by resource\n- record — create, read, update, delete, associate, disassociate, share, unshare, set_state, add_to_solution, remove_from_solution, list_solutions, add_solution_component, remove_from_access_team, remove_from_queue\n- bulk — upsert (default), delete, delete_job (alias async_delete), delete_job_status\n- file — info, upload, download, delete\n- deleted — list (default), detail, undo, status, turn, empty\n- demo — generate (default)",
      "type": "string",
      "enum": [
        "create",
        "read",
        "update",
        "delete",
        "associate",
        "disassociate",
        "add_to_solution",
        "remove_from_solution",
        "list_solutions",
        "add_solution_component",
        "share",
        "unshare",
        "set_state",
        "remove_from_access_team",
        "remove_from_queue",
        "upsert",
        "delete_job",
        "async_delete",
        "delete_job_status",
        "info",
        "upload",
        "download",
        "list",
        "detail",
        "undo",
        "status",
        "turn",
        "empty",
        "generate"
      ]
    },
    "entity_name": {
      "description": "Table display or logical name. For bulk delete_job and async_delete, supply the exact table logical name here.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "record_id": {
      "description": "Record GUID for record and file actions or deleted detail. For bulk delete_job_status, supply the job GUID here.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name (for record solution actions).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Options for the selected resource and action. Pass a field object in fields_json. For bulk upsert, choose inline rows in records_json or a local JSON or CSV file in records_file_path. For record sharing, provide either user_id or team_id.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "fields_json": {
          "type": [
            "object",
            "string"
          ],
          "description": "record create or update. Map logical column names to values.",
          "properties": {
            "name": {
              "description": "Example field. The value type depends on table metadata."
            },
            "description": {
              "description": "Example description field."
            }
          },
          "additionalProperties": true
        },
        "records_json": {
          "type": "array",
          "description": "bulk upsert. Inline rows. Supply exactly one of records_json or records_file_path.",
          "items": {
            "type": "object",
            "description": "Row fields keyed by logical column name.",
            "properties": {
              "name": {
                "description": "Example field. The value type depends on table metadata."
              },
              "description": {
                "description": "Example description field."
              }
            },
            "additionalProperties": true
          }
        },
        "records_file_path": {
          "type": "string",
          "description": "bulk upsert. Local .json or .csv file path. Supply exactly one of records_file_path or records_json."
        },
        "columns": {
          "type": "string",
          "description": "record read. Comma-separated column logical names."
        },
        "related_entity_name": {
          "type": "string",
          "description": "record associate or disassociate. Related table logical name."
        },
        "related_record_id": {
          "type": "string",
          "description": "record associate or disassociate. Related record GUID."
        },
        "relationship_name": {
          "type": "string",
          "description": "record associate or disassociate. Relationship schema name."
        },
        "component_type": {
          "type": [
            "string",
            "integer"
          ],
          "description": "record add_solution_component. Solution component name or code."
        },
        "bypass_custom_logic": {
          "type": "boolean",
          "description": "Skip custom plug-ins and workflows when supported. Requires System Administrator.",
          "default": false
        },
        "partition_id": {
          "type": "string",
          "description": "record delete or bulk delete. Elastic Table partition key value (partitionId)."
        },
        "user_id": {
          "type": "string",
          "description": "record share, unshare, or remove_from_access_team. Target user GUID."
        },
        "team_id": {
          "type": "string",
          "description": "record share or unshare. Target team GUID."
        },
        "team_template_id": {
          "type": "string",
          "description": "record remove_from_access_team. Access Team Template GUID."
        },
        "access_rights": {
          "type": "array",
          "description": "record share. Access rights such as Read or Write. Defaults to Read.",
          "items": {
            "type": "string"
          }
        },
        "state": {
          "type": [
            "string",
            "integer"
          ],
          "description": "record set_state. Desired Dataverse state label or integer code."
        },
        "status": {
          "type": [
            "string",
            "integer"
          ],
          "description": "record set_state. Desired status reason label or integer code."
        },
        "key_fields": {
          "type": "array",
          "description": "bulk upsert. Logical names of alternate-key columns.",
          "items": {
            "type": "string"
          }
        },
        "record_ids": {
          "type": "array",
          "description": "bulk delete or deleted undo. Record GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "preview": {
          "type": "boolean",
          "description": "bulk delete or delete_job. Preview without deleting.",
          "default": true
        },
        "fetchxml": {
          "type": "string",
          "description": "bulk delete_job. FetchXML selecting the matching rows."
        },
        "job_name": {
          "type": "string",
          "description": "bulk delete_job. Asynchronous bulk delete job name."
        },
        "batch_size": {
          "type": "integer",
          "description": "bulk delete. Rows per batch.",
          "default": 25
        },
        "max_parallelism": {
          "type": "integer",
          "description": "bulk upsert or delete. Parallelism limit. Bulk delete defaults to 4."
        },
        "importsequencenumber": {
          "type": "integer",
          "description": "bulk delete. Positive import sequence number."
        },
        "send_email": {
          "type": "boolean",
          "description": "bulk delete_job. Send an email when the job completes.",
          "default": false
        },
        "bypass_recycle_bin": {
          "type": "boolean",
          "description": "bulk delete_job. Permanently bypass Recycle Bin (BulkDeleteOptions.CanRecoverDeletedRecords=false). Requires System Administrator and 2FA.",
          "default": false
        },
        "column_name": {
          "type": "string",
          "description": "file. File or image column logical name."
        },
        "file_path": {
          "type": "string",
          "description": "file. Local path for upload."
        },
        "content_base64": {
          "type": "string",
          "description": "file upload. Inline base64-encoded data."
        },
        "file_name": {
          "type": "string",
          "description": "file upload. Name for inline data."
        },
        "full_size": {
          "type": "boolean",
          "description": "file download. Request the full-size image.",
          "default": false
        },
        "name_filter": {
          "type": "string",
          "description": "deleted list. Filter by record name."
        },
        "max_records": {
          "type": "integer",
          "description": "deleted list. Limit results.",
          "default": 100
        },
        "turn": {
          "type": "string",
          "description": "deleted turn. Use on or off."
        },
        "retention_days": {
          "type": "integer",
          "description": "deleted turn. Retention in days.",
          "default": 30
        },
        "name_prefix": {
          "type": "string",
          "description": "deleted undo. Prefix for restored record names.",
          "default": "[RESTORE] "
        },
        "from_date": {
          "type": "string",
          "description": "demo. ISO 8601 start date."
        },
        "to_date": {
          "type": "string",
          "description": "demo. ISO 8601 end date."
        },
        "count": {
          "type": "integer",
          "description": "demo. Number of rows to generate.",
          "default": 10
        },
        "fields": {
          "type": "string",
          "description": "demo. Comma-separated column logical names."
        },
        "seed": {
          "type": "integer",
          "description": "demo. Seed for reproducible demo data."
        },
        "field_overrides": {
          "type": [
            "array",
            "string"
          ],
          "description": "demo. Value-generation rules per column.",
          "items": {
            "type": "object",
            "description": "Demo field override.",
            "properties": {
              "logicalname": {
                "type": "string",
                "description": "Column logical name."
              },
              "operator": {
                "type": "string",
                "description": "Generation operator, such as eq or in."
              },
              "values": {
                "type": "array",
                "description": "Values to use for the selected operator.",
                "items": {
                  "description": "Value for the target Dataverse field."
                }
              }
            },
            "additionalProperties": true
          }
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
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Inferred from source — reference when writing `payload.fetchxml` for `resource='bulk', action='delete_job'`. |

## When To Use

- Create, read, update, delete, change state (`set_state`), associate/disassociate, share/unshare, manage solution membership, or remove records from access teams/queues (`resource: "record"`).
- Run parallel bulk upserts up to 5,000 rows (`resource: "bulk", action: "upsert"`), synchronous bulk deletes up to 100 explicit GUIDs (`action: "delete"`), or asynchronous native `BulkDeleteRequest` jobs for large/filtered sets (`action: "delete_job"` / `delete_job_status`).
- Inspect, upload, download, or delete Dataverse file and image columns (`resource: "file"`), manage soft-deleted Recycle Bin records (`resource: "deleted"`), or generate realistic demo records (`resource: "demo"`).

## Notes

- Single-record `delete`, `remove_from_access_team`, `remove_from_queue`, `file` `delete`, `bulk` `delete`/`delete_job`, and `deleted` `empty`/`turn` enforce safety checks and interactive MCP Elicitation (with System Administrator + 2FA confirmation for `deleted` `empty` and `bulk` `delete_job` with `bypass_recycle_bin: true`).
- `bulk` `upsert` accepts up to 5,000 rows per call via EITHER inline `payload.records_json` OR a local `.json`/`.csv` path in `payload.records_file_path` (mutually exclusive), with optional alternate-key matching via `payload.key_fields`.
- `bulk` `delete` and `bulk` `delete_job` default `payload.preview` to `true` so you can verify matched rows before deleting. Elastic Tables accept `payload.partition_id` on `record` `delete` and `bulk` `delete`.
- `deleted` `list` uses `datasource="bin"` FetchXML; `action: "undo"` restores one (`record_id`) or multiple (`payload.record_ids`) soft-deleted records via the SDK `Restore` request.
- Optional instruction guide via `read_instruction`: `docs://data_operations_guide` (sections: `record_share`, `field_formats`, `bulk_upsert`, `bulk_delete`, `bulk_delete_job`).
- Replaces the former standalone tools `manage_record`, `upsert_records`, `manage_record_file`, `manage_deleted_records`, and `generate_demo_data`.

## Example

```json
{
  "resource": "record",
  "action": "read",
  "entity_name": "account",
  "record_id": "00000000-0000-0000-0000-000000000001",
  "payload": {
    "columns": "name,accountnumber,statecode"
  }
}
```

## Output

Returns a structured JSON object matching the resource/action: created/updated/read record fields, parallel upsert/delete counts with per-row failure details, async bulk-delete job ID/status, file metadata or download path, Recycle Bin listings/restore outcomes, or generated demo row counts.

## Prompt Examples

- "Use `manage_data` to bulk upsert 200 contacts from `./imports/contacts.csv` matched by the `emailaddress1` alternate key."
- "Preview an asynchronous bulk delete job for inactive test `account` records using `manage_data` (`resource='bulk', action='delete_job'`)."
- "List recently soft-deleted `contact` records in the Recycle Bin and restore a specific record with `manage_data` (`resource='deleted'`)."

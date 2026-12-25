## Summary

| Field | Value |
|---|---|
| Tool name | `manage_data` |
| MCP title | `Manage Dataverse records, bulk upserts and deletes, record files, deleted records, and demo data` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageDataTool.cs` |
| Estimated token count | `~3754 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Dataverse records, associations, sharing, bulk operations, files/images, Recycle Bin and demo data. Queries: query_data.
- 'record': create | read | read_by_key | update | delete (supports payload.partition_id on create/read/delete and ttlinseconds on create for Elastic Tables; blocks partitionid update) | set_state | assign | merge | qualify_lead | win_opportunity | close_incident | send_email | calculate_rollup | add_to_queue | pick_from_queue (pick) | release_to_queue (release) | route_to_queue (route) | add_to_access_team | associate | disassociate | add_to_solution | remove_from_solution | list_solutions | add_solution_component | share | set_share | unshare | remove_from_access_team | remove_from_queue
- 'connection': list (default) | detail | create | update | delete (Dataverse connection records; distinct from connection_ref)
- 'import': list_maps | detail_map | create_map | update_map | delete_map | replace_mappings | validate | submit | status | list_dataflows | detail_dataflow (blocks private dataflow mutations)
- 'bulk': upsert (default, GUID/alternate key, max 5000) | update_only | set_state | assign | associate | disassociate | delete (max 100 GUIDs, row-version checked or elastic DeleteMultiple) | delete_job/async_delete | delete_job_status | count | schedule_delete | list_schedules | cancel_schedule | transaction (bounded atomic, excludes Elastic/Virtual/protected).
- 'file': info | upload | download | delete | undo. Delete backs up file/full image locally. Restore same record and host.
- 'deleted': list (default), detail, undo, status, turn, set_retention (ON), empty (org-wide, SysAdmin + 2FA)
- 'duplicates': retrieve (single record RetrieveDuplicates) | bulk_detect (BulkDetectDuplicates job) | results (paged duplicaterecord pairs; never merges/deletes source records)
- 'demo': generate (default)
Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: record_share; record_extended; field_formats; bulk_upsert; bulk_batch; bulk_delete; bulk_delete_job; bulk_schedule_transaction; duplicates; file delete and undo=file_backup
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `entity_name` | `string | null` | No | `null` | Display/logical name. delete_job/async_delete: exact logical name. Omit for remove_from_queue or add_solution_component. |
| `record_id` | `string | null` | No | `null` | Record/file/deleted GUID. remove_from_queue: queueitem. add_solution_component: component. delete_job_status: job. File undo: from backup. |
| `solution_name` | `string | null` | No | `null` | record: unmanaged display/unique name |
| `payload` | `object` | No | - | Share: user_id or team_id. File undo: backup_path. |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "record",
        "connection",
        "import",
        "bulk",
        "file",
        "deleted",
        "duplicates",
        "demo"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "create",
        "read",
        "read_by_key",
        "update",
        "delete",
        "associate",
        "disassociate",
        "add_to_solution",
        "remove_from_solution",
        "list_solutions",
        "add_solution_component",
        "share",
        "set_share",
        "unshare",
        "set_state",
        "assign",
        "merge",
        "qualify_lead",
        "win_opportunity",
        "close_incident",
        "send_email",
        "calculate_rollup",
        "add_to_queue",
        "pick_from_queue",
        "pick",
        "release_to_queue",
        "release",
        "route_to_queue",
        "route",
        "add_to_access_team",
        "remove_from_access_team",
        "remove_from_queue",
        "list_maps",
        "detail_map",
        "create_map",
        "update_map",
        "delete_map",
        "replace_mappings",
        "validate",
        "submit",
        "list_dataflows",
        "detail_dataflow",
        "upsert",
        "update_only",
        "delete_job",
        "async_delete",
        "delete_job_status",
        "count",
        "schedule_delete",
        "list_schedules",
        "cancel_schedule",
        "transaction",
        "info",
        "upload",
        "download",
        "list",
        "detail",
        "undo",
        "status",
        "turn",
        "set_retention",
        "empty",
        "retrieve",
        "bulk_detect",
        "results",
        "generate"
      ]
    },
    "entity_name": {
      "description": "Display/logical name. delete_job/async_delete: exact logical name. Omit for remove_from_queue or add_solution_component.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "record_id": {
      "description": "Record/file/deleted GUID. remove_from_queue: queueitem. add_solution_component: component. delete_job_status: job. File undo: from backup.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "record: unmanaged display/unique name",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Share: user_id or team_id. File undo: backup_path.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "fields_json": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "name": {
              "description": "Field"
            },
            "description": {
              "description": "Field"
            }
          },
          "additionalProperties": true,
          "description": "record create/update by logical name"
        },
        "keys": {
          "type": "object",
          "properties": {
            "name": {
              "description": "Field"
            },
            "description": {
              "description": "Field"
            }
          },
          "additionalProperties": true,
          "description": "record read_by_key: alternate key map preserving string values (e.g. '001')"
        },
        "key_values": {
          "type": "object",
          "properties": {
            "name": {
              "description": "Field"
            },
            "description": {
              "description": "Field"
            }
          },
          "additionalProperties": true,
          "description": "record read_by_key: alias for keys"
        },
        "owner_id": {
          "type": "string",
          "description": "record/bulk assign: systemuser or team GUID"
        },
        "owner_type": {
          "type": "string",
          "description": "record/bulk assign: owner table",
          "enum": [
            "systemuser",
            "team"
          ]
        },
        "target_id": {
          "type": "string",
          "description": "record merge: destination record GUID"
        },
        "subordinate_id": {
          "type": "string",
          "description": "record merge: subordinate record GUID (must differ from target_id)"
        },
        "perform_parenting_checks": {
          "type": "boolean",
          "description": "record merge: PerformParentingChecks",
          "default": true
        },
        "update_content": {
          "type": "object",
          "properties": {
            "name": {
              "description": "Field"
            },
            "description": {
              "description": "Field"
            }
          },
          "additionalProperties": true,
          "description": "record merge: destination field updates (ignored for incident)"
        },
        "create_account": {
          "type": "boolean",
          "description": "qualify_lead: create account"
        },
        "create_contact": {
          "type": "boolean",
          "description": "qualify_lead: create contact"
        },
        "create_opportunity": {
          "type": "boolean",
          "description": "qualify_lead: create opportunity"
        },
        "opportunity_currency_id": {
          "type": "string",
          "description": "qualify_lead: transactioncurrency GUID"
        },
        "opportunity_customer_id": {
          "type": "string",
          "description": "qualify_lead: customer GUID"
        },
        "opportunity_customer_type": {
          "type": "string",
          "description": "qualify_lead: customer table",
          "enum": [
            "account",
            "contact"
          ]
        },
        "source_campaign_id": {
          "type": "string",
          "description": "qualify_lead: campaign GUID"
        },
        "subject": {
          "type": "string",
          "description": "win_opportunity/close_incident: activity subject"
        },
        "actual_revenue": {
          "type": "number",
          "description": "win_opportunity: actual revenue"
        },
        "actual_end": {
          "type": "string",
          "description": "win_opportunity: ISO 8601 actual close date"
        },
        "description": {
          "type": "string",
          "description": "win_opportunity/close_incident: resolution/close description"
        },
        "time_spent": {
          "type": "integer",
          "description": "close_incident: billable minutes",
          "minimum": 0
        },
        "email_id": {
          "type": "string",
          "description": "send_email: email record GUID (alternative to record_id)"
        },
        "field_name": {
          "type": "string",
          "description": "record calculate_rollup: rollup column logical name"
        },
        "tracking_token": {
          "type": "string",
          "description": "send_email: optional tracking token"
        },
        "records_json": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "description": "Field"
              },
              "description": {
                "description": "Field"
              }
            },
            "additionalProperties": true,
            "description": "Row fields keyed by logical column name."
          },
          "description": "bulk upsert/batch: inline XOR records_file_path"
        },
        "records": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "description": "Field"
              },
              "description": {
                "description": "Field"
              }
            },
            "additionalProperties": true,
            "description": "Batch item fields."
          },
          "description": "bulk update_only/set_state/assign/associate/disassociate: inline rows"
        },
        "items": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "id": {
                "type": "string",
                "description": "Target record GUID"
              },
              "relationship": {
                "type": "string",
                "description": "Relationship schema name"
              },
              "related_entity": {
                "type": "string",
                "description": "Related table logical name"
              },
              "related_id": {
                "type": "string",
                "description": "Related record GUID"
              }
            },
            "additionalProperties": true,
            "description": "Association item."
          },
          "description": "bulk associate/disassociate: association items"
        },
        "records_file_path": {
          "type": "string",
          "description": "bulk upsert: local .json/.csv XOR records_json"
        },
        "continue_on_error": {
          "type": "boolean",
          "description": "bulk batch: ExecuteMultiple ContinueOnError (non-atomic)",
          "default": true
        },
        "dry_run": {
          "type": "boolean",
          "description": "bulk batch/schedule/transaction: preview without writes",
          "default": false
        },
        "relationship": {
          "type": "string",
          "description": "bulk associate/disassociate: default relationship schema name"
        },
        "related_entity": {
          "type": "string",
          "description": "bulk associate/disassociate: default related table logical name"
        },
        "primary_entity_role": {
          "type": "string",
          "description": "bulk associate/disassociate: self-referencing role",
          "enum": [
            "Referencing",
            "Referenced"
          ]
        },
        "entities": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk count: table logical/display names"
        },
        "entity_names": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk count: alias for entities"
        },
        "fetch_xml": {
          "type": "string",
          "description": "bulk schedule_delete: filtered FetchXML"
        },
        "filter": {
          "type": "string",
          "description": "bulk schedule_delete: OData/FetchXML filter condition"
        },
        "recurrence_pattern": {
          "type": "string",
          "description": "bulk schedule_delete: e.g. FREQ=DAILY;INTERVAL=1;"
        },
        "start_date_time": {
          "type": "string",
          "description": "bulk schedule_delete: ISO 8601 start time (converted to UTC)"
        },
        "time_zone": {
          "type": "string",
          "description": "bulk schedule_delete: IANA/Windows timezone ID"
        },
        "to_recipients": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk schedule_delete: systemuser GUIDs"
        },
        "cc_recipients": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk schedule_delete: systemuser GUIDs"
        },
        "include_completed": {
          "type": "boolean",
          "description": "bulk list_schedules: include completed/canceled schedules",
          "default": false
        },
        "async_operation_id": {
          "type": "string",
          "description": "bulk cancel_schedule: asyncoperation GUID"
        },
        "operations": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "operation": {
                "type": "string",
                "enum": [
                  "create",
                  "update",
                  "delete",
                  "associate",
                  "disassociate",
                  "set_state",
                  "assign"
                ]
              },
              "entity": {
                "type": "string",
                "description": "Table logical name"
              },
              "id": {
                "type": "string",
                "description": "Record GUID"
              }
            },
            "additionalProperties": true,
            "description": "Transaction item."
          },
          "description": "bulk transaction: bounded allowlist atomic operations (max 50)"
        },
        "operations_json": {
          "type": "string",
          "description": "bulk transaction: JSON array string of operations"
        },
        "columns": {
          "type": "string",
          "description": "record read: CSV logical names"
        },
        "related_entity_name": {
          "type": "string",
          "description": "associate/disassociate: logical name"
        },
        "related_record_id": {
          "type": "string",
          "description": "associate/disassociate: GUID"
        },
        "relationship_name": {
          "type": "string",
          "description": "associate/disassociate: schema name"
        },
        "component_type": {
          "type": [
            "string",
            "integer"
          ],
          "description": "add_solution_component: name/code"
        },
        "bypass_custom_logic": {
          "type": "boolean",
          "description": "Skip plugins/workflows. SysAdmin only",
          "default": false
        },
        "partition_id": {
          "type": "string",
          "description": "Elastic partitionId for record create/read/delete (and bulk delete); blocked on record update"
        },
        "user_id": {
          "type": "string",
          "description": "share/unshare/remove_from_access_team GUID"
        },
        "team_id": {
          "type": "string",
          "description": "share/unshare GUID"
        },
        "team_template_id": {
          "type": "string",
          "description": "remove_from_access_team GUID"
        },
        "access_rights": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "Read",
              "Write",
              "Append",
              "AppendTo",
              "Delete",
              "Assign",
              "Share",
              "None"
            ]
          },
          "description": "share/set_share: default Read for share; [] or ['None'] revokes in set_share"
        },
        "replace": {
          "type": "boolean",
          "description": "share: true replaces exact direct rights instead of merging",
          "default": false
        },
        "state": {
          "type": [
            "string",
            "integer"
          ],
          "description": "set_state: label/code"
        },
        "status": {
          "type": [
            "string",
            "integer"
          ],
          "description": "set_state: reason label/code"
        },
        "key_fields": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk upsert: alternate key logical names"
        },
        "record_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "bulk delete or deleted undo: GUIDs"
        },
        "preview": {
          "type": "boolean",
          "description": "bulk delete/delete_job",
          "default": true
        },
        "fetchxml": {
          "type": "string",
          "description": "bulk delete_job / duplicates bulk_detect"
        },
        "job_name": {
          "type": "string",
          "description": "bulk delete_job / duplicates bulk_detect"
        },
        "matching_entity_name": {
          "type": "string",
          "description": "duplicates retrieve: matching table logical name"
        },
        "template_id": {
          "type": "string",
          "description": "duplicates bulk_detect: email template GUID"
        },
        "recurrence_start_time": {
          "type": "string",
          "description": "duplicates bulk_detect: ISO 8601 start time"
        },
        "page": {
          "type": "integer",
          "description": "duplicates retrieve/results: 1-based page number",
          "minimum": 1
        },
        "cursor": {
          "type": "string",
          "description": "duplicates retrieve/results: opaque paging cookie"
        },
        "batch_size": {
          "type": "integer",
          "description": "bulk delete: 1-100",
          "default": 25
        },
        "max_parallelism": {
          "type": "integer",
          "description": "bulk delete 1-4 (default 4), upsert 0 server hint or 1-52"
        },
        "importsequencenumber": {
          "type": "integer",
          "description": "bulk delete: positive"
        },
        "send_email": {
          "type": "boolean",
          "description": "delete_job completion",
          "default": false
        },
        "bypass_recycle_bin": {
          "type": "boolean",
          "description": "delete_job: permanent. SysAdmin + 2FA",
          "default": false
        },
        "column_name": {
          "type": "string",
          "description": "file/image logical name"
        },
        "file_path": {
          "type": "string",
          "description": "file upload: local absolute/workspace path or http(s):// URL"
        },
        "content_base64": {
          "type": "string",
          "description": "upload < 1 MB, requires file_name"
        },
        "file_name": {
          "type": "string",
          "description": "Inline upload"
        },
        "full_size": {
          "type": "boolean",
          "description": "Image download",
          "default": false
        },
        "backup_path": {
          "type": "string",
          "description": "file undo: delete .meta.json or companion binary"
        },
        "name_filter": {
          "type": "string",
          "description": "deleted list"
        },
        "max_records": {
          "type": "integer",
          "description": "deleted list",
          "default": 100
        },
        "turn": {
          "type": "string",
          "description": "deleted: Recycle Bin",
          "enum": [
            "on",
            "off"
          ]
        },
        "retention_days": {
          "type": "integer",
          "description": "deleted turn/set_retention: 1-30",
          "default": 30
        },
        "name_prefix": {
          "type": "string",
          "description": "deleted undo",
          "default": "[RESTORE] "
        },
        "from_date": {
          "type": "string",
          "description": "demo: required ISO 8601, ask if missing"
        },
        "to_date": {
          "type": "string",
          "description": "demo: required ISO 8601, ask if missing"
        },
        "count": {
          "type": "integer",
          "description": "demo: 1-500",
          "default": 10
        },
        "fields": {
          "type": "string",
          "description": "demo: CSV logical names"
        },
        "seed": {
          "type": "integer",
          "description": "demo"
        },
        "destination_queue_id": {
          "type": "string",
          "description": "add_to_queue/route_to_queue: queue GUID"
        },
        "source_queue_id": {
          "type": "string",
          "description": "add_to_queue: optional source queue GUID"
        },
        "queue_item_id": {
          "type": "string",
          "description": "pick/release/route: queueitem GUID"
        },
        "worker_id": {
          "type": "string",
          "description": "pick_from_queue: systemuser/team GUID"
        },
        "remove_queue_item": {
          "type": "boolean",
          "description": "pick_from_queue: remove item after pick",
          "default": false
        },
        "endpoint_id": {
          "type": "string",
          "description": "route_to_queue: destination queue/user/team GUID"
        },
        "connection_id": {
          "type": "string",
          "description": "connection GUID"
        },
        "record1_entity": {
          "type": "string",
          "description": "connection record1 table"
        },
        "record1_id": {
          "type": "string",
          "description": "connection record1 GUID"
        },
        "record1_role_id": {
          "type": "string",
          "description": "connection record1 role GUID"
        },
        "record2_entity": {
          "type": "string",
          "description": "connection record2 table"
        },
        "record2_id": {
          "type": "string",
          "description": "connection record2 GUID"
        },
        "record2_role_id": {
          "type": "string",
          "description": "connection record2 role GUID"
        },
        "effective_start": {
          "type": "string",
          "description": "connection start ISO 8601"
        },
        "effective_end": {
          "type": "string",
          "description": "connection end ISO 8601"
        },
        "import_map_id": {
          "type": "string",
          "description": "import: importmap GUID"
        },
        "import_id": {
          "type": "string",
          "description": "import: import GUID"
        },
        "import_file_id": {
          "type": "string",
          "description": "import: importfile GUID"
        },
        "dataflow_id": {
          "type": "string",
          "description": "import: msdyn_dataflow GUID"
        },
        "mappings": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "source_attribute_name": {
                "type": "string"
              },
              "target_attribute_name": {
                "type": "string"
              }
            },
            "additionalProperties": true
          },
          "description": "import: columnmapping specs"
        },
        "csv_content": {
          "type": "string",
          "description": "import: inline CSV text"
        },
        "target_entity_name": {
          "type": "string",
          "description": "import: target table logical name"
        },
        "field_overrides": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "logicalname": {
                "type": "string",
                "description": "Logical name"
              },
              "operator": {
                "type": "string",
                "enum": [
                  "eq",
                  "in",
                  "startswith",
                  "endswith",
                  "contains",
                  "regex"
                ]
              },
              "values": {
                "type": "array",
                "items": {
                  "description": "Value for the target Dataverse field."
                },
                "description": "Operator values"
              }
            },
            "additionalProperties": true,
            "description": "Demo field override."
          },
          "description": "demo by column"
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

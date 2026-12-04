## Summary

| Field | Value |
|---|---|
| Tool name | `manage_data` |
| MCP title | Manage Dataverse records, bulk upserts and deletes, record files, deleted records, and demo data |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageDataTool.cs` |
| Estimated token count | ~2175 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Manage Dataverse runtime data: single-record CRUD/associations/solutions/sharing, parallel bulk upsert, synchronous bulk delete (up to 100 explicit GUIDs), asynchronous BulkDelete jobs for large or filtered sets, file/image columns, soft-deleted records (Recycle Bin), and realistic demo data.

RESOURCES & ACTIONS:
- 'record': create | read | update | delete | set_state | associate | disassociate | add_to_solution | remove_from_solution | list_solutions | add_solution_component | share | unshare
- 'bulk': upsert (default) — parallel create/update/upsert by GUID or alternate key (up to 5,000 rows). delete — synchronous row-version checked transactions for up to 100 explicit GUIDs. delete_job (alias async_delete) — preview or submit a confirmed native asynchronous BulkDeleteRequest for large or filtered sets without sending record GUID arrays. delete_job_status — read job progress and counts.
- 'file': info | upload | download | delete — Dataverse file and image columns
- 'deleted': list (default) | detail | restore | status | turn — Recycle Bin / soft-deleted records
- 'demo': generate (default) — generate realistic demo records with date distribution

Read docs://data_operations_guide for full payload keys and JSON syntax. For read-only queries, use query_data.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'record', 'bulk', 'file', 'deleted', or 'demo'. |
| `action` | `string` | No | - | Actions by resource<br>- record — create, read, update, delete, associate, disassociate, share, unshare, set_state, add_to_solution, remove_from_solution, list_solutions, add_solution_component<br>- bulk — upsert (default), delete, delete_job (alias async_delete), delete_job_status<br>- file — info, upload, download, delete<br>- deleted — list (default), detail, restore, status, turn<br>- demo — generate (default) |
| `entity_name` | `string \| null` | No | `null` | Table display or logical name. For bulk delete_job and async_delete, supply the exact table logical name here. |
| `record_id` | `string \| null` | No | `null` | Record GUID for record and file actions or deleted detail. For bulk delete_job_status, supply the job GUID here. |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name (for record solution actions). |
| `payload` | `object` | No | - | Options for the selected resource and action. Pass a field object in fields_json. For bulk upsert, choose inline rows in records_json or a local JSON or CSV file in records_file_path. For record sharing, provide either user_id or team_id. See docs://data_operations_guide. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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
      "description": "Actions by resource\n- record — create, read, update, delete, associate, disassociate, share, unshare, set_state, add_to_solution, remove_from_solution, list_solutions, add_solution_component\n- bulk — upsert (default), delete, delete_job (alias async_delete), delete_job_status\n- file — info, upload, download, delete\n- deleted — list (default), detail, restore, status, turn\n- demo — generate (default)",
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
        "upsert",
        "delete_job",
        "async_delete",
        "delete_job_status",
        "info",
        "upload",
        "download",
        "list",
        "detail",
        "restore",
        "status",
        "turn",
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
      "description": "Options for the selected resource and action. Pass a field object in fields_json. For bulk upsert, choose inline rows in records_json or a local JSON or CSV file in records_file_path. For record sharing, provide either user_id or team_id. See docs://data_operations_guide.",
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
        "user_id": {
          "type": "string",
          "description": "record share or unshare. Target user GUID."
        },
        "team_id": {
          "type": "string",
          "description": "record share or unshare. Target team GUID."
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
          "description": "bulk delete or deleted restore. Record GUIDs.",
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
          "description": "deleted restore. Prefix for restored record names.",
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
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | Referenced by tool metadata. Field type formats, FetchXML relationship joins, and search syntax. Read when constructing record values, FetchXML joins, or Dataverse Search queries. |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Inferred from source. Returns the XML schema defining the FetchXML query language. Structure: fetch > entity > attribute, filter, link-entity, order. Note: The query_data(mode='fetchxml') tool description and docs://data_operations_guide provide a curated guide. This schema is for advanced/edge cases. |

## When To Use

Work with individual records, bulk operations, file and image columns, the Recycle Bin, and demo data.

## Notes

- Place resource arguments in payload as documented. Use structured JSON for fields_json and records_json, or select a local JSON or CSV file with records_file_path.
- Bulk upserts accept up to 5,000 rows per call and can partially succeed. Check the per-row results before retrying.
- Synchronous bulk delete previews by default and accepts up to 100 directly selected records. Native asynchronous delete jobs accept a table and an optional FetchXML filter. Both block protected system tables and follow the Elicitation policy for submission.
- Pass entity_name at the top level for delete_job. Pass the async operation GUID in top-level record_id for delete_job_status. For a whole-table job the interactive form also requires the table logical name.
- Single-record deletion, file deletion, and disabling the Recycle Bin also follow the Elicitation policy.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.

## Example

```json
{
  "resource": "record",
  "action": "read",
  "entity_name": "account",
  "record_id": "11111111-1111-1111-1111-111111111111",
  "payload": {
    "columns": "name,statecode"
  }
}
```

This bulk upsert updates Accounts with matching GUIDs and creates missing Accounts with the supplied GUIDs.

```json
{
  "resource": "bulk",
  "action": "upsert",
  "entity_name": "account",
  "payload": {
    "records_json": [
      {
        "accountid": "11111111-1111-1111-1111-111111111111",
        "name": "Contoso"
      },
      {
        "accountid": "22222222-2222-2222-2222-222222222222",
        "name": "Fabrikam"
      }
    ]
  }
}
```

```json
{
  "resource": "bulk",
  "action": "delete_job",
  "entity_name": "account",
  "payload": {
    "preview": true
  }
}
```

```json
{
  "resource": "bulk",
  "action": "delete_job_status",
  "record_id": "11111111-1111-1111-1111-111111111111"
}
```

## Output

Returns action-specific fields. Bulk upsert includes created, updated, failed and per-row items. A submitted delete job returns jobId. Job status includes state and counts when available.

## Prompt Examples

- "Read the name and state of this Account."
- "Preview the records selected by this bulk delete filter."
- "Check the progress and failure count for this bulk delete job."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_record` |
| MCP title | `Manage a single record (CRUD)` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRecordTool.cs` |
| Estimated token count | `~614 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
CRUD a single Dataverse record. Actions: 'read' (read-only) | 'create', 'update', 'delete' (IRREVERSIBLE), 'associate', 'disassociate' (mutations). Record changes are live immediately — no publish needed.

WHEN TO USE:
- Create / read / update / delete a single record by GUID
- Partial-update specific fields without rewriting whole record
- Associate/disassociate two records via an N:N relationship
- Verify a record before destructive changes

For field value formats, lookup targets and delete considerations, read docs://data_operations_guide before constructing fields_json.

RELATED TOOLS:
- get_tables → entity/attribute names before building fields_json
- execute_fetchxml → find lookup GUIDs and record_id
- upsert_records → bulk create or update multiple records
- execute_webapi → raw OData JSON/annotations
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'create', 'read', 'update', 'delete', 'associate', 'disassociate'. |
| `entity_name` | `string` | No | `""` | Entity logical name (e.g., 'account'). |
| `record_id` | `string` | No | `""` | GUID of the primary record. Required for read/update/delete/associate/disassociate; must be empty for create. |
| `fields_json` | `string` | No | `""` | JSON object of field values. Required: create/update. Polymorphic lookup: 'fieldname@targetentity' key. Activity party fields (to/from/cc/bcc/requiredattendees/optionalattendees): JSON array of {"id":"<guid>","type":"<entity>"}. Single party auto-wrapped: {"id":"<guid>","type":"<entity>"}. Optional: "addressused":"email". Regular lookup: {"fieldname": "guid"}. |
| `columns` | `string` | No | `""` | Read only. Comma-separated columns. Empty = all. |
| `related_entity_name` | `string` | No | `""` | Related Entity Name for associate/disassociate. |
| `related_record_id` | `string` | No | `""` | Related Record GUID for associate/disassociate. |
| `relationship_name` | `string` | No | `""` | N:N Relationship Name for associate/disassociate. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'create', 'read', 'update', 'delete', 'associate', 'disassociate'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity logical name (e.g., 'account').",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "GUID of the primary record. Required for read/update/delete/associate/disassociate; must be empty for create.",
      "type": "string",
      "default": ""
    },
    "fields_json": {
      "description": "JSON object of field values. Required: create/update. Polymorphic lookup: 'fieldname@targetentity' key. Activity party fields (to/from/cc/bcc/requiredattendees/optionalattendees): JSON array of {\"id\":\"<guid>\",\"type\":\"<entity>\"}. Single party auto-wrapped: {\"id\":\"<guid>\",\"type\":\"<entity>\"}. Optional: \"addressused\":\"email\". Regular lookup: {\"fieldname\": \"guid\"}.",
      "type": "string",
      "default": ""
    },
    "columns": {
      "description": "Read only. Comma-separated columns. Empty = all.",
      "type": "string",
      "default": ""
    },
    "related_entity_name": {
      "description": "Related Entity Name for associate/disassociate.",
      "type": "string",
      "default": ""
    },
    "related_record_id": {
      "description": "Related Record GUID for associate/disassociate.",
      "type": "string",
      "default": ""
    },
    "relationship_name": {
      "description": "N:N Relationship Name for associate/disassociate.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | The tool description says to read docs://data_operations_guide before constructing fields_json — it defines the field value formats, lookup targets, and delete considerations used by create/update. |

## When To Use

- Create or update a single record with any mix of field types (text, money, option values, lookups, activity party lists) in one call — updates are partial, only the fields you pass change.
- Read a record by GUID before deleting or modifying it, optionally narrowing the payload with a `columns` list.
- Delete a single record by GUID when you know it is safe (delete is irreversible — verify first with `read`).
- Link or unlink two records through an N:N many-to-many relationship without touching the intersect entity directly.
- Fix a single record found by `search_records`/`execute_fetchxml` instead of running a bulk job.

## Notes

- Validation is strict: `record_id` must be a GUID for read/update/delete/associate/disassociate, must be empty for create, and `fields_json` is required for create/update; associate/disassociate need `related_entity_name`, `related_record_id`, and `relationship_name` together.
- `delete` is irreversible — no confirmation gate is built in, so verify the record with `action='read'` first and consider dry-run mode.
- Dry-run mode: create/update/delete/associate/disassociate all return a `[DryRun]` summary (`status: "not_executed"`) without touching Dataverse.
- Entity and related-entity names resolve Display Name first, then logical name; ambiguous `fields_json` keys (e.g. two fields with the same display name) return candidate matches — re-call with the logical name.
- Record changes are live immediately — no publish is needed for data operations.
- For bulk creation or updates of many records, use `upsert_records` instead; this tool is one record per call.

## Example

```json
{
  "action": "update",
  "entity_name": "account",
  "record_id": "cef0cf0f-d6a2-f111-aaac-000d3a3ae456",
  "fields_json": "{\"revenue\": 75000, \"numberofemployees\": 40, \"primarycontactid\": \"8b1cdfc5-2f9e-f111-b8dd-6045bd05941e\"}"
}
```

## Output

Success returns structured JSON (`CrudResult`) with a `[Success]`-prefixed `summary` line plus `action`, `entity`, `id`, `status` ("created"/"read"/"updated"/"deleted"/"associated"/"disassociated"), and `fieldsUpdated` for create/update; `read` also returns a `fields` dictionary of formatted values (the `summary` itself is the full record text). Errors return `[Error]` text with a `[Hint]` (e.g. "Use get_tables to discover entity logical names") and `IsError: true`; dry-run results use a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_record` to create a new account with a name, revenue, and primary contact."
- "Use `manage_record` to read the account record cef0cf0f-d6a2-f111-aaac-000d3a3ae456 and then update its phone number."
- "Check the contact record with `manage_record` and summarize what I should do next before deleting it."

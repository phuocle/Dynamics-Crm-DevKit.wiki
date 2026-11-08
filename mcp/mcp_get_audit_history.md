## Summary

| Field | Value |
|---|---|
| Tool name | `get_audit_history` |
| MCP title | `Get record audit history` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetAuditHistoryTool.cs` |
| Estimated token count | `~595 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Browse audit events or inspect field-level changes for one Dataverse record.

WHEN TO USE:
- Identify who changed a record, when, and which logical fields changed
- Browse recent audited create/update/delete/state events

RELATED TOOLS:
- get_plugin_trace_logs → plugin execution traces
- get_system_jobs → asynchronous failures
- get_tables → verify entity and attribute logical names
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Entity Display/logical name. Required with record_id. Optional in browse mode. |
| `record_id` | `string` | No | `""` | GUID → detail mode. Empty = browse list. |
| `minutes_ago` | `integer` | No | `1440` | Last N min. Default 1440 (24h). Max 43200. Ignored if from_date set. |
| `user_filter` | `string` | No | `""` | User name (contains) or email. Empty = all users. |
| `operation` | `string` | No | `""` | Create, Update, Delete, Activate, Deactivate, Assign, Merge, Cascade, SetState. Empty = all. |
| `attribute_name` | `string` | No | `""` | Detail mode only. Filter one field. Error if set without record_id. |
| `max_records` | `integer` | No | `50` | Default 50. Max 500. |
| `from_date` | `string` | No | `""` | ISO 8601. Overrides minutes_ago. |
| `to_date` | `string` | No | `""` | ISO 8601. With from_date. Default = now. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Entity Display/logical name. Required with record_id. Optional in browse mode.",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "GUID → detail mode. Empty = browse list.",
      "type": "string",
      "default": ""
    },
    "minutes_ago": {
      "description": "Last N min. Default 1440 (24h). Max 43200. Ignored if from_date set.",
      "type": "integer",
      "default": 1440
    },
    "user_filter": {
      "description": "User name (contains) or email. Empty = all users.",
      "type": "string",
      "default": ""
    },
    "operation": {
      "description": "Create, Update, Delete, Activate, Deactivate, Assign, Merge, Cascade, SetState. Empty = all.",
      "type": "string",
      "default": ""
    },
    "attribute_name": {
      "description": "Detail mode only. Filter one field. Error if set without record_id.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "Default 50. Max 500.",
      "type": "integer",
      "default": 50
    },
    "from_date": {
      "description": "ISO 8601. Overrides minutes_ago.",
      "type": "string",
      "default": ""
    },
    "to_date": {
      "description": "ISO 8601. With from_date. Default = now.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Find out who changed a record, when, and exactly which fields changed — detail mode via `record_id` returns oldValue/newValue per field.
- Browse recent audited Create/Update/Delete/Assign/SetState events across an entity (or all entities) inside a time window.
- Trace one field's full value history by combining `record_id` with `attribute_name` in detail mode.
- Investigate suspicious or unexpected changes by filtering on `user_filter` (name fragment or exact email) and `operation`.

## Notes

- Audit must be enabled on the entity/fields; zero results (empty `entries[]`) is a success, not an error.
- `minutes_ago` is clamped to 1-43200 (30 days), `max_records` to 1-500; `from_date`/`to_date` (ISO 8601) override `minutes_ago`, and `from_date` after `to_date` is rejected.
- A `user_filter` containing `@` is resolved to a systemuserid (filters server-side by id); an ambiguous email returns an error listing the matching users, and a name fragment filters client-side while paging through every audit page to avoid false zeros.
- `attribute_name` requires `record_id` (validation error otherwise); entity and attribute names are resolved Display Name first, and option-set/boolean/lookup values are rendered with user-localized labels.
- Validation errors (missing entity_name with record_id, non-GUID record_id, invalid operation) return `[Error]` plus `[Hint]`; all filtering is read-only with no side effects.

## Example

```json
{
  "entity_name": "account",
  "record_id": "8115f847-6191-f111-b8da-70a8a5aea0ed",
  "attribute_name": "name",
  "minutes_ago": 43200
}
```

## Output

Success returns structured `GetAuditHistoryResult` JSON: `mode` (browse/detail), `entityName`, `recordId` (detail only), `timeScope`, `totalCount`, and `entries[]` — browse entries carry `timestamp`/`user`/`action`/`entity`/`recordName`/`recordId`/`operation`, detail entries add `changes[]` with `logicalName`/`displayName`/`oldValue`/`newValue`; `summary` starts with `[Success]`, e.g. `[Success] account (last 30d): 5 entries.`
Errors return `[Error]` text plus a `[Hint]` describing what to pass instead.

## Prompt Examples

- "Show me how to use `get_audit_history` to see who changed the credit limit on this account last week."
- "Use `get_audit_history` to list every delete event on the contact table in the last 30 days."
- "Check the audit trail of this record with `get_audit_history` and summarize what I should do next."

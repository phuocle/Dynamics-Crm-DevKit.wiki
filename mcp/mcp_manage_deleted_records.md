## Summary

| Field | Value |
|---|---|
| Tool name | `manage_deleted_records` |
| MCP title | `List/detail/restore/check-status of soft-deleted Dataverse records` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageDeletedRecordsTool.cs` |
| Estimated token count | `~1078 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage soft-deleted (recycle bin) records. Actions: 'list', 'detail', 'status' (read-only) | 'restore', 'turn' (mutations). Soft-deleted records stay recoverable up to the retention period (1-30 days, default 30), then are auto-purged. Bin exposes record attributes only (no deletedon/deletedby; use modifiedOn as delete-time proxy).

WHEN TO USE:
- List or inspect records in the recycle bin before restoring
- Restore one or many deleted records back to the live table (restore prepends name_prefix, default '[RESTORE] ', to the primary name)
- Check (status) or toggle (turn on/off) the org-level 'Keep deleted Dataverse records' setting

RELATED TOOLS:
- manage_record → live CRUD; delete becomes soft-delete when the bin is ON
- get_audit_history → who deleted a record and when
- execute_webapi → raw access (Restore action is redirected here)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `"list"` | Action: 'list' (default) | 'detail' | 'restore' | 'status' | 'turn'. |
| `entity_name` | `string` | No | `""` | Entity Display/logical name. Required for list, detail, and restore, including mixed-entity restores. Not used for status or turn. |
| `record_id` | `string` | No | `""` | Single GUID. detail: required. list: not used. restore: optional if record_ids set. |
| `record_ids` | `array` | No | `null` | Array of GUIDs (preferred for restore). detail/list: not used. restore: alternative to record_id. |
| `name_filter` | `string` | No | `""` | Search by primary attribute value (contains, case-insensitive). list only. Empty = all deleted records of entity. |
| `max_records` | `integer` | No | `100` | Max records. list: default 100, max 5000. detail/restore/status/turn: not used. |
| `turn` | `string` | No | `""` | Toggle direction for action='turn': 'on' to enable soft-delete, 'off' to disable. Required when action='turn'. |
| `retention_days` | `integer` | No | `30` | Retention days for action='turn' turn='on'. Integer 1..30 inclusive. Default 30. Ignored for turn='off' or other actions. |
| `name_prefix` | `string` | No | `"[RESTORE] "` | restore only. Prefix prepended to the primary name of each restored record. Default '[RESTORE] '. Pass '' (empty string) to restore names unchanged. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "Action: 'list' (default) | 'detail' | 'restore' | 'status' | 'turn'.",
      "type": "string",
      "default": "list"
    },
    "entity_name": {
      "description": "Entity Display/logical name. Required for list, detail, and restore, including mixed-entity restores. Not used for status or turn.",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "Single GUID. detail: required. list: not used. restore: optional if record_ids set.",
      "type": "string",
      "default": ""
    },
    "record_ids": {
      "description": "Array of GUIDs (preferred for restore). detail/list: not used. restore: alternative to record_id.",
      "type": "array",
      "items": {
        "type": "string"
      },
      "default": null
    },
    "name_filter": {
      "description": "Search by primary attribute value (contains, case-insensitive). list only. Empty = all deleted records of entity.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "Max records. list: default 100, max 5000. detail/restore/status/turn: not used.",
      "type": "integer",
      "default": 100
    },
    "turn": {
      "description": "Toggle direction for action='turn': 'on' to enable soft-delete, 'off' to disable. Required when action='turn'.",
      "type": "string",
      "default": ""
    },
    "retention_days": {
      "description": "Retention days for action='turn' turn='on'. Integer 1..30 inclusive. Default 30. Ignored for turn='off' or other actions.",
      "type": "integer",
      "default": 30
    },
    "name_prefix": {
      "description": "restore only. Prefix prepended to the primary name of each restored record. Default '[RESTORE] '. Pass '' (empty string) to restore names unchanged.",
      "type": "string",
      "default": "[RESTORE] "
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- List or inspect soft-deleted records in the recycle bin for an entity before restoring them, with a case-insensitive name filter.
- Restore one or many deleted records back to the live table in a single call, optionally prefixing their primary names (default `[RESTORE] `) so restored rows are recognizable.
- Check whether the org-level "Keep deleted Dataverse records" setting is on and how many tables are enabled (`action='status'`).
- Enable or disable soft-delete org-wide and set the retention window (`action='turn'` with `retention_days`).

## Notes

- `list`, `detail`, and `status` are read-only; `restore` and `turn` mutate. `restore` accepts `record_ids` (preferred batch) or a single `record_id`, and returns per-record `restored`/`failed` results — one failure does not stop the others.
- The bin exposes record attributes only — there is no deletedon/deletedby; `modifiedOn` is the delete-time proxy and `expiresOn` = modifiedOn + retention (1-30 days, default 30). Records past the window are auto-purged and unrecoverable.
- Queries use FetchXML `datasource='bin'`; OData `$filter` on `deletionstatecode` is unreliable, which is why `execute_webapi` redirects bin queries and the `Restore` action here.
- `detail` on a record not in the bin is a Success with `notFound: true` and a hint to check whether the record is live via `manage_record` (it may never have existed or may be restored already).
- `turn` requires `turn='on'` or `turn='off'` explicitly (anything else is rejected to avoid accidental toggles); `restore` and `turn` support dry-run (`[DryRun]` preview).

## Example

```json
{
  "action": "restore",
  "entity_name": "account",
  "record_ids": ["c0bdf484-989e-f111-b8dd-6045bd05941e", "bb80dea3-2f9e-f111-b8dd-6045bd05941e"],
  "name_prefix": ""
}
```

## Output

Success returns structured JSON (`ManageDeletedRecordsResult`): `list` returns `records[]` with `recordId`, `recordName`, `modifiedOn`, `expiresOn`, `canRestore`; `detail` adds a formatted attribute map; `restore` returns `totalRequested`/`restored`/`failed` plus per-record results; `status` returns `softDeleteSupported`, `currentRetentionDays`/`maxRetentionDays`, `enabledTableCount`, and `warnings`. Fully successful summaries are `[Success]`, all-failed restores return `[Error]`-style text, mixed results `[Partial]`; validation errors return `[Error]` with a `[Hint]` for missing entity names or invalid GUIDs.

## Prompt Examples

- "Show me how to use `manage_deleted_records` to find the accounts someone deleted last week."
- "Use `manage_deleted_records` to restore the deleted contact records without renaming them."
- "Check whether the recycle bin is enabled with `manage_deleted_records` and summarize what I should do next."

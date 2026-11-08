## Summary

| Field | Value |
|---|---|
| Tool name | `get_system_jobs` |
| MCP title | `List and inspect system jobs` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetSystemJobsTool.cs` |
| Estimated token count | `~756 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List asynchronous system jobs or inspect one job with its diagnostic messages.

WHEN TO USE:
- Debug async failures (list failed → detail for message + friendlyMessage)
- Monitor bulk ops (operation_type='bulk_delete'/'import'/'solution')
- Trace one request (correlation_id across jobs)
- Async plugin failures: combine with get_plugin_trace_logs

RELATED TOOLS:
- get_plugin_trace_logs → plugin execution traces (sync + async)
- get_workflows → classic workflow definitions (background + realtime)
- get_flows → Power Automate cloud flows + run history
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `record_id` | `string` | No | `""` | GUID → detail. Empty = list. |
| `entity_name` | `string` | No | `""` | Filter by entity Display Name or logical name (e.g. 'Account' or 'account'). |
| `status` | `string` | No | `"failed"` | failed/succeeded/waiting/in_progress/canceled/all. |
| `operation_type` | `string` | No | `""` | plugin/workflow/bulk_delete/import/goal_rollup/solution/all. |
| `name_filter` | `string` | No | `""` | Name contains. |
| `correlation_id` | `string` | No | `""` | GUID. Trace one request across jobs. |
| `minutes_ago` | `integer` | No | `0` | 0 = 1440 (24h) default. Max 43200. |
| `max_records` | `integer` | No | `50` | Max 500. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "record_id": {
      "description": "GUID → detail. Empty = list.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Filter by entity Display Name or logical name (e.g. 'Account' or 'account').",
      "type": "string",
      "default": ""
    },
    "status": {
      "description": "failed/succeeded/waiting/in_progress/canceled/all.",
      "type": "string",
      "default": "failed"
    },
    "operation_type": {
      "description": "plugin/workflow/bulk_delete/import/goal_rollup/solution/all.",
      "type": "string",
      "default": ""
    },
    "name_filter": {
      "description": "Name contains.",
      "type": "string",
      "default": ""
    },
    "correlation_id": {
      "description": "GUID. Trace one request across jobs.",
      "type": "string",
      "default": ""
    },
    "minutes_ago": {
      "description": "0 = 1440 (24h) default. Max 43200.",
      "type": "integer",
      "default": 0
    },
    "max_records": {
      "description": "Max 500.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Debug failed asynchronous jobs — the default `status=failed` listing surfaces `errorCode` and `friendlyMessage` for async plugin and workflow failures.
- Monitor long-running bulk operations (`bulk_delete`, `import`, `solution`) while they execute.
- Trace every job belonging to one request by filtering with the `correlationId` GUID taken from a list result.
- Investigate one job in depth with `record_id` to get the raw diagnostic `message` alongside `friendlyMessage`.

## Notes

- `record_id` switches to detail mode (must be a GUID; not-found returns an error pointing back to list mode). Detail adds `createdOn`, `retryCount`, `depth`, and the raw `message` field on top of the list entry shape.
- `status` defaults to `failed` and accepts failed/succeeded/waiting/in_progress/canceled/all; `operation_type` maps groups of operationtype codes (plugin=1/54, workflow=10, bulk_delete=13/23, import=5/17, goal_rollup=40, solution=202/203/204); invalid values return `[Error]` with the accepted list.
- The time window defaults to the last 24 hours (`minutes_ago` 0 or negative) and is clamped to 30 days (43200 minutes); `waiting` and `all` statuses filter on `createdon` because waiting jobs have no `startedon`.
- `max_records` is clamped to 1-500 (default 50); `correlation_id` must be a valid GUID; `entity_name` is resolved display-name-first with a `get_tables` hint on failure.
- `executionTime` is human-formatted (391ms, 6.1s, 3m 5s); a zero-result list is a success, not an error. Read-only; validation errors follow the `[Error]`/`[Hint]` convention.

## Example

```json
{
  "status": "failed",
  "operation_type": "plugin",
  "minutes_ago": 1440,
  "max_records": 25
}
```

## Output

- List mode returns `mode=list` with `totalCount`, `timeScope` (e.g. `last 24h`), echoed filters, `jobs[]` (`jobId`, `name`, `operationType`, `status`/`state`, `startedOn`/`completedOn`, `executionTime`, `errorCode`, `correlationId`, `owner`, `friendlyMessage`), and a summary line prefixed `[Success]`, e.g. `[Success] 3 failed system jobs (last 30d).`
- Detail mode (`record_id`) returns `mode=detail` with one job including `message` and `friendlyMessage`; the summary is one concise line that only mentions error/friendly message availability when present.
- Validation errors return `IsError=true` with `[Error]`/`[Hint]` pairs (invalid status/operation_type, non-GUID `record_id`/`correlation_id`, unresolvable `entity_name`, not-found job).

## Prompt Examples

- "Show me how to use `get_system_jobs` to find out why the async plugin on contact keeps failing."
- "Use `get_system_jobs` to watch the solution import while it runs and tell me when it is done."
- "Check the failed system jobs of the last 24 hours with `get_system_jobs` and summarize what I should do next."

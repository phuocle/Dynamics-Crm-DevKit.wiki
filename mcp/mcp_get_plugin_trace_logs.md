## Summary

| Field | Value |
|---|---|
| Tool name | `get_plugin_trace_logs` |
| MCP title | `List and inspect plugin trace logs` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetPluginTraceLogsTool.cs` |
| Estimated token count | `~532 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List recent plugin trace logs or inspect one trace with diagnostic details.

WHEN TO USE:
- Diagnose synchronous or asynchronous plugin execution
- Correlate traces by entity, message, plugin type, or request ID

RELATED TOOLS:
- get_plugins → plugin registrations and steps
- get_system_jobs → asynchronous job failures
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `record_id` | `string` | No | `""` | plugintracelog GUID → detail. Empty = list. |
| `type_name` | `string` | No | `""` | Plugin type name (contains). NOT table name. |
| `entity_name` | `string` | No | `""` | Primary entity Display/logical name. |
| `message_name` | `string` | No | `""` | SDK message: Create, Update, Delete, etc. |
| `mode` | `string` | No | `""` | 'sync' / 'async'. Empty = both. |
| `correlation_id` | `string` | No | `""` | GUID. Trace one request across logs. |
| `minutes_ago` | `integer` | No | `0` | 0 = 60 min default. Max 43200 (30d). |
| `max_records` | `integer` | No | `50` | Default 50. Max 200. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "record_id": {
      "description": "plugintracelog GUID → detail. Empty = list.",
      "type": "string",
      "default": ""
    },
    "type_name": {
      "description": "Plugin type name (contains). NOT table name.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Primary entity Display/logical name.",
      "type": "string",
      "default": ""
    },
    "message_name": {
      "description": "SDK message: Create, Update, Delete, etc.",
      "type": "string",
      "default": ""
    },
    "mode": {
      "description": "'sync' / 'async'. Empty = both.",
      "type": "string",
      "default": ""
    },
    "correlation_id": {
      "description": "GUID. Trace one request across logs.",
      "type": "string",
      "default": ""
    },
    "minutes_ago": {
      "description": "0 = 60 min default. Max 43200 (30d).",
      "type": "integer",
      "default": 0
    },
    "max_records": {
      "description": "Default 50. Max 200.",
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

- List recent plugin traces with assembly-qualified type name, message, entity, sync/async mode, depth, and duration.
- Correlate every trace of one request by passing its `correlation_id`.
- Filter traces by plugin type substring (`type_name`), primary entity, or SDK message to isolate the step you are debugging.
- Inspect one trace in detail mode to read the full `messageBlock` trace output and `exceptionDetails` of a failing plugin.

## Notes

- `record_id` switches to detail mode (adds `messageBlock`/`exceptionDetails`); a non-GUID or not-found ID returns `[Error]` with a hint to use list mode first.
- List filters: `type_name` is a contains-match on the plugin type name (not the table name); `entity_name` is resolved Display Name first; `message_name` matches exactly; `mode` accepts sync/async (also 'synchronous'/'asynchronous') and any other value is rejected.
- `minutes_ago` defaults to 60 when 0 or negative and is clamped to 43200 (30 days); `max_records` is clamped to 1-200 (default 50).
- Traces exist only where plugin trace logging is enabled on the step — 0 results is a success (`totalCount: 0`), not an error.
- Read-only; list results are ordered by `createdon` descending and `timeScope` is echoed in the response (e.g. `last 1d`).

## Example

```json
{
  "entity_name": "account",
  "message_name": "Create",
  "minutes_ago": 43200,
  "max_records": 5
}
```

## Output

Success returns structured `GetPluginTraceLogsResult` JSON: `mode` (list/detail), `totalCount`, `timeScope`, `entityName` (when filtered), and `traces[]` — list entries carry id, typeName, messageName, primaryEntity, mode, operationType, depth, durationMs, correlationId, pluginStepId, requestId, isSystemCreated, createdOn; detail entries add `messageBlock` and `exceptionDetails`; `summary` starts with `[Success]`, e.g. `[Success] 1 plugin trace log on account (last 30d).`
Errors return `[Error]` plus `[Hint]` — invalid mode, non-GUID record_id/correlation_id, or a not-found trace.

## Prompt Examples

- "Show me how to use `get_plugin_trace_logs` to debug why my async plugin failed on account create."
- "Use `get_plugin_trace_logs` to pull all traces recorded today for one correlation id."
- "Check the latest plugin traces on the contact table with `get_plugin_trace_logs` and summarize what I should do next."

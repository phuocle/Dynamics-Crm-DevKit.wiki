## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_diagnostics` |
| MCP title | `Inspect audit history, traces, system jobs, record access, POA, and health checks` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectDiagnosticsTool.cs` |
| Estimated token count | `~996 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Inspect Dataverse runtime diagnostics, execution traces, audit history, and pre-release health checks.

RESOURCES:
- 'audit': browse recent audit events or inspect field-level changes for one record (record_id + entity_name)
- 'plugin_traces': list recent plugin trace logs or inspect one trace by record_id
- 'system_jobs': list asynchronous system jobs (default status='failed') or inspect one job by record_id
- 'record_access': inspect direct shares for entity_name + record_id and effective rights for one optional User or Team
- 'poa_report': count Activity POA rows by type and access source
- 'health_check': pre-release audit for active layers, missing dependencies, unfiltered Update plugins, empty env vars, and audit/trace summary

Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: record_access, poa_report
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'audit', 'plugin_traces', 'system_jobs', 'record_access', 'poa_report', or 'health_check'. |
| `record_id` | `string, null` | No | `null` | Record GUID. Required for record_access. For audit record detail, also pass entity_name. For poa_report, optionally filter by one activity GUID. |
| `entity_name` | `string, null` | No | `null` | Entity Display/logical name (required for record_access and for audit with record_id). For poa_report, omit to include all Activity types. |
| `minutes_ago` | `integer, null` | No | `null` | Lookback minutes (max 43200). Defaults: audit=1440, plugin_traces=60, system_jobs=1440. |
| `max_records` | `integer, null` | No | `null` | List cap (default 50; max: audit/system_jobs/record_access=500, plugin_traces=200). |
| `correlation_id` | `string, null` | No | `null` | GUID to trace one request across plugin_traces or system_jobs. |
| `options` | `object` | No | - | Resource filters. audit: {user_filter, operation, attribute_name, from_date, to_date}. plugin_traces: {type_name, message_name, mode}. system_jobs: {status, operation_type, name_filter}. record_access: {user_id or team_id}. health_check: {solution_name, checks, severity_filter}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'audit', 'plugin_traces', 'system_jobs', 'record_access', 'poa_report', or 'health_check'.",
      "type": "string",
      "enum": [
        "audit",
        "plugin_traces",
        "system_jobs",
        "record_access",
        "poa_report",
        "health_check"
      ]
    },
    "record_id": {
      "description": "Record GUID. Required for record_access. For audit record detail, also pass entity_name. For poa_report, optionally filter by one activity GUID.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "Entity Display/logical name (required for record_access and for audit with record_id). For poa_report, omit to include all Activity types.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "minutes_ago": {
      "description": "Lookback minutes (max 43200). Defaults: audit=1440, plugin_traces=60, system_jobs=1440.",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "max_records": {
      "description": "List cap (default 50; max: audit/system_jobs/record_access=500, plugin_traces=200).",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "correlation_id": {
      "description": "GUID to trace one request across plugin_traces or system_jobs.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "options": {
      "description": "Resource filters. audit: {user_filter, operation, attribute_name, from_date, to_date}. plugin_traces: {type_name, message_name, mode}. system_jobs: {status, operation_type, name_filter}. record_access: {user_id or team_id}. health_check: {solution_name, checks, severity_filter}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "user_filter": {
          "type": "string",
          "description": "audit. Filter by user name or GUID."
        },
        "operation": {
          "type": "string",
          "description": "audit. Filter by operation."
        },
        "attribute_name": {
          "type": "string",
          "description": "audit. Filter by column logical name."
        },
        "from_date": {
          "type": "string",
          "description": "audit. ISO 8601 start date."
        },
        "to_date": {
          "type": "string",
          "description": "audit. ISO 8601 end date."
        },
        "type_name": {
          "type": "string",
          "description": "plugin_traces. Filter by plug-in class name."
        },
        "message_name": {
          "type": "string",
          "description": "plugin_traces. Filter by SDK message name."
        },
        "mode": {
          "type": "string",
          "description": "plugin_traces. Filter synchronous or asynchronous execution using sync or async."
        },
        "status": {
          "type": "string",
          "description": "system_jobs. Filter by job status.",
          "default": "failed"
        },
        "operation_type": {
          "type": "string",
          "description": "system_jobs. Filter by operation type."
        },
        "name_filter": {
          "type": "string",
          "description": "system_jobs. Filter by job name."
        },
        "user_id": {
          "type": "string",
          "description": "record_access. User GUID."
        },
        "team_id": {
          "type": "string",
          "description": "record_access. Team GUID."
        },
        "solution_name": {
          "type": "string",
          "description": "health_check. Solution display or unique name."
        },
        "checks": {
          "type": "array",
          "description": "health_check. Check names to run.",
          "items": {
            "type": "string"
          }
        },
        "severity_filter": {
          "type": "string",
          "description": "health_check. Filter findings by severity.",
          "default": "all"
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

```text
This tool does not require any MCP resources.
```

## When To Use

- Browse recent Dataverse audit events or inspect field-level before/after audit changes for a specific record (`resource: "audit"`).
- Investigate plug-in failures and trace output (`plugin_traces`) or failed/waiting asynchronous jobs (`system_jobs`), optionally correlated by `correlation_id`.
- Troubleshoot record sharing and effective access rights (`record_access`), measure Activity POA table bloat (`poa_report`), or run a pre-release environment/solution `health_check`.

## Notes

- Read-only and idempotent across all six resources (`audit`, `plugin_traces`, `system_jobs`, `record_access`, `poa_report`, `health_check`).
- `minutes_ago` is capped at `43200` (30 days); defaults are `1440` for `audit`/`system_jobs` and `60` for `plugin_traces`. `system_jobs` defaults `options.status` to `'failed'`.
- `record_access` requires both `entity_name` and `record_id`, and accepts an optional `options.user_id` or `options.team_id` to evaluate effective rights for one principal.
- `health_check` audits Active Unmanaged Layers, Missing Dependencies, unfiltered Update plug-ins, empty Environment Variables, and recent trace/audit summaries, optionally scoped via `options.solution_name`, `options.checks`, and `options.severity_filter`.
- Optional instruction guide via `read_instruction`: `docs://data_operations_guide` (sections: `record_access`, `poa_report`).
- Replaces the former standalone tools `get_audit_history`, `get_plugin_trace_logs`, and `get_system_jobs` (and adds `record_access`, `poa_report`, and `health_check`).

## Example

```json
{
  "resource": "plugin_traces",
  "entity_name": "account",
  "minutes_ago": 120,
  "max_records": 20
}
```

## Output

Returns a structured JSON object with the matched diagnostic records, trace detail (`messageblock`, exception details), system job status/messages, direct shares and effective access mask, Activity POA breakdown, or categorized health-check findings, plus a `[Success]` summary.

## Prompt Examples

- "Use `inspect_diagnostics` to inspect recent failed plug-in traces on `account` from the last 2 hours and summarize the root cause."
- "Check why a user cannot edit a specific `opportunity` record using `inspect_diagnostics` (`resource='record_access'`)."
- "Run a pre-release `health_check` for solution `ContosoCore` with `inspect_diagnostics` and list all blockers and warnings."

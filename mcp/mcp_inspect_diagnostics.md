## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_diagnostics` |
| MCP title | `Inspect audit history, traces, system jobs, record access, POA, and health checks` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectDiagnosticsTool.cs` |
| Estimated token count | `~1411 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Inspect Dataverse diagnostics, audit history and pre-release health.
- 'audit': events, field changes (record_id + entity_name), or detail by audit_id (RetrieveAuditDetails)
- 'plugin_traces' and 'system_jobs': list or detail by record_id. Jobs default to failed.
- 'solution_history': msdyn_solutionhistory (history) or importjob XML errors (import_log)
- 'record_access': direct shares and effective user/team rights
- 'poa_report': POA counts for Activity, regular table (scope='table'), or org-wide top_n (scope='organization')
- 'workflow_log': Classic workflow execution step logs (list, steps, detail) with redacted errors and cursor paging
- 'import_log': Read-only paged importlog line errors (PII redacted; never re-submits)
- 'health_check': active layers, dependencies, unfiltered Update plugins, empty env vars, audit/trace
Cloud runs: inspect_automation flows. Audit config: manage_admin audit.
Optional read_instruction (name | sections):
- docs://data_operations_guide | sections: record_access, poa_report, workflow_log
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `record_id` | `string | null` | No | `null` | Detail GUID: trace, job, poa_report or audit (+entity_name). Required for record_access |
| `entity_name` | `string | null` | No | `null` | Display/logical name for record_access and audit detail. Omit for all POA activities |
| `minutes_ago` | `integer | null` | No | `null` | Max 43200. Default 1440, plugin_traces 60 |
| `max_records` | `integer | null` | No | `null` | Default 50. Max audit/system_jobs/record_access 500, plugin_traces 200 |
| `correlation_id` | `string | null` | No | `null` | GUID to trace one request across plugin_traces or system_jobs. |
| `options` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "audit",
        "plugin_traces",
        "system_jobs",
        "solution_history",
        "record_access",
        "poa_report",
        "workflow_log",
        "import_log",
        "health_check"
      ]
    },
    "record_id": {
      "description": "Detail GUID: trace, job, poa_report or audit (+entity_name). Required for record_access",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "Display/logical name for record_access and audit detail. Omit for all POA activities",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "minutes_ago": {
      "description": "Max 43200. Default 1440, plugin_traces 60",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "max_records": {
      "description": "Default 50. Max audit/system_jobs/record_access 500, plugin_traces 200",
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
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "user_filter": {
          "type": "string",
          "description": "audit: display name/email"
        },
        "operation": {
          "type": "string",
          "description": "audit/solution_history: operation or action name",
          "enum": [
            "Create",
            "Update",
            "Delete",
            "Activate",
            "Deactivate",
            "Assign",
            "Merge",
            "Cascade",
            "SetState",
            "UserAccess",
            "Login",
            "Share",
            "ModifyShare",
            "Unshare"
          ]
        },
        "action_code": {
          "type": "string",
          "description": "audit: numeric action code"
        },
        "audit_id": {
          "type": "string",
          "description": "audit (action='detail'): audit record GUID for RetrieveAuditDetails"
        },
        "attribute_name": {
          "type": "string",
          "description": "audit: logical name"
        },
        "from_date": {
          "type": "string",
          "description": "audit/workflow_log/solution_history: ISO 8601"
        },
        "to_date": {
          "type": "string",
          "description": "audit/workflow_log/solution_history: ISO 8601"
        },
        "type_name": {
          "type": "string",
          "description": "plugin_traces: class"
        },
        "message_name": {
          "type": "string",
          "description": "plugin_traces"
        },
        "mode": {
          "type": "string",
          "description": "plugin_traces",
          "enum": [
            "sync",
            "async"
          ]
        },
        "errors_only": {
          "type": "boolean",
          "description": "plugin_traces: only traces with exceptions",
          "default": false
        },
        "min_duration_ms": {
          "type": "integer",
          "description": "plugin_traces: minimum execution duration ms",
          "minimum": 0
        },
        "pluginstepid": {
          "type": "string",
          "description": "plugin_traces: SdkMessageProcessingStep GUID"
        },
        "status": {
          "type": "string",
          "description": "system_jobs/workflow_log/solution_history",
          "default": "failed",
          "enum": [
            "failed",
            "succeeded",
            "waiting",
            "in_progress",
            "canceled",
            "running",
            "all"
          ]
        },
        "operation_type": {
          "type": "string",
          "description": "system_jobs",
          "enum": [
            "plugin",
            "workflow",
            "bulk_delete",
            "import",
            "duplicate_detection",
            "rollup_calculate",
            "rollup_calculate_single",
            "rollup_mass_calculate",
            "goal_rollup",
            "solution",
            "all"
          ]
        },
        "name_filter": {
          "type": "string",
          "description": "system_jobs"
        },
        "import_job_id": {
          "type": "string",
          "description": "solution_history (import_log): importjob GUID"
        },
        "import_file_id": {
          "type": "string",
          "description": "import_log: importfile GUID"
        },
        "import_id": {
          "type": "string",
          "description": "import_log: import GUID"
        },
        "line_number": {
          "type": "integer",
          "description": "import_log: line number filter",
          "minimum": 1
        },
        "error_number": {
          "type": "integer",
          "description": "import_log: error code filter"
        },
        "async_operation_id": {
          "type": "string",
          "description": "solution_history (import_log): asyncoperation GUID"
        },
        "page": {
          "type": "integer",
          "description": "solution_history: page number",
          "minimum": 1
        },
        "user_id": {
          "type": "string",
          "description": "record_access GUID"
        },
        "team_id": {
          "type": "string",
          "description": "record_access GUID"
        },
        "scope": {
          "type": "string",
          "description": "poa_report",
          "enum": [
            "activity",
            "table",
            "organization"
          ]
        },
        "top_n": {
          "type": "integer",
          "description": "poa_report (scope='organization'): 1-100",
          "minimum": 1
        },
        "cursor": {
          "type": "string",
          "description": "poa_report/workflow_log/solution_history: opaque nextCursor for paging"
        },
        "action": {
          "type": "string",
          "description": "workflow_log/audit/solution_history",
          "enum": [
            "list",
            "steps",
            "detail",
            "history",
            "import_log"
          ]
        },
        "workflow_id": {
          "type": "string",
          "description": "workflow_log: classic workflow GUID (category=0)"
        },
        "instance_id": {
          "type": "string",
          "description": "workflow_log: workflow instance/asyncoperation GUID"
        },
        "asyncoperation_id": {
          "type": "string",
          "description": "workflow_log: alias for instance_id"
        },
        "solution_name": {
          "type": "string",
          "description": "health_check/solution_history: display/unique name"
        },
        "checks": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "active_layers",
              "missing_dependencies",
              "plugin_filtering",
              "env_vars",
              "audit_summary"
            ]
          },
          "description": "health_check"
        },
        "include_findings": {
          "type": "boolean",
          "description": "health_check: false for status and counts only",
          "default": true
        },
        "severity_filter": {
          "type": "string",
          "description": "health_check",
          "default": "all",
          "enum": [
            "all",
            "warning",
            "error"
          ]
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

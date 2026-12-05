## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_diagnostics` |
| MCP title | Inspect audit history, traces, system jobs, record access, POA, and health checks |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectDiagnosticsTool.cs` |
| Estimated token count | ~1105 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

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
| `record_id` | `string \| null` | No | `null` | Record GUID. Required for record_access. For audit record detail, also pass entity_name. For poa_report, optionally filter by one activity GUID. |
| `entity_name` | `string \| null` | No | `null` | Entity Display/logical name (required for record_access and for audit with record_id). For poa_report, omit to include all Activity types. |
| `minutes_ago` | `integer \| null` | No | `null` | Lookback minutes (max 43200). Defaults: audit=1440, plugin_traces=60, system_jobs=1440. |
| `max_records` | `integer \| null` | No | `null` | List cap (default 50; max: audit/system_jobs/record_access=500, plugin_traces=200). |
| `correlation_id` | `string \| null` | No | `null` | GUID to trace one request across plugin_traces or system_jobs. |
| `options` | `object` | No | - | Resource filters. audit: {user_filter, operation, attribute_name, from_date, to_date}. plugin_traces: {type_name, message_name, mode}. system_jobs: {status, operation_type, name_filter}. record_access: {user_id or team_id}. health_check: {solution_name, checks, severity_filter}. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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

This tool does not require any MCP resources.

## When To Use

Investigate failures, audit changes, record access, and solution health.

## Notes

- Supply record_id for trace or job detail, and entity_name plus record_id for a specific record’s audit history or access. Use options to supply resource-specific filters.
- Use options.user_id or options.team_id with record_access to check one principal.
- Instruction guide sections are indexed at the end of the tool description and read with `read_instruction`; both `name` and `section` are required, and the `docs://` guides are not MCP resources.

## Example

```json
{
  "resource": "plugin_traces",
  "record_id": "11111111-1111-1111-1111-111111111111"
}
```

```json
{
  "resource": "audit",
  "entity_name": "account",
  "record_id": "11111111-1111-1111-1111-111111111111",
  "minutes_ago": 1440
}
```

## Output

Depending on the resource, returns audit changes, trace details such as messageBlock, job details, record access rights, POA counts, or health check findings.

## Prompt Examples

- "Explain this plugin trace and identify the failing step."
- "Show the latest failed asynchronous jobs."
- "Check whether this user has effective access to the specified Account."

## Summary

| Field | Value |
|---|---|
| Tool name | `get_flows` |
| MCP title | `List Power Automate cloud flows and run history` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetFlowsTool.cs` |
| Estimated token count | `~745 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Power Automate cloud flows + run history. Modes: no flow_id = list (filtered); flow_id + action='list' = detail + last 5 runs; flow_id + action='runs' = extended run history. For classic (category=0) workflows use get_workflows.

WHEN TO USE:
- List flows by name/owner/status
- Inspect a specific flow + recent runs
- Drill into run history with status_filter (debug failures)

For cloud-flow list/detail/run modes and filters, read docs://server_logic_guide.

RELATED TOOLS:
- get_workflows → classic workflows (category=0)
- get_business_process_flows → BPF definitions + stages
- get_business_rules → client-side business rules
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `flow_id` | `string` | No | `""` | GUID. Empty = list. Set: action determines detail vs runs. |
| `action` | `string` | No | `"list"` | 'list' or 'runs'. 'runs' needs flow_id. |
| `name_filter` | `string` | No | `""` | list only. Name contains. |
| `owner_filter` | `string` | No | `""` | list only. Owner contains. |
| `status` | `string` | No | `"active"` | 'active' / 'draft' / 'suspended' / 'all'. |
| `status_filter` | `string` | No | `""` | runs only: succeeded/failed/running/cancelled/waiting/paused/skipped/suspended. |
| `minutes_ago` | `integer` | No | `1440` | runs only. Default 1440 (last 24h). Max 43200. |
| `max_records` | `integer` | No | `50` | 1–250. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "flow_id": {
      "description": "GUID. Empty = list. Set: action determines detail vs runs.",
      "type": "string",
      "default": ""
    },
    "action": {
      "description": "'list' or 'runs'. 'runs' needs flow_id.",
      "type": "string",
      "default": "list"
    },
    "name_filter": {
      "description": "list only. Name contains.",
      "type": "string",
      "default": ""
    },
    "owner_filter": {
      "description": "list only. Owner contains.",
      "type": "string",
      "default": ""
    },
    "status": {
      "description": "'active' / 'draft' / 'suspended' / 'all'.",
      "type": "string",
      "default": "active"
    },
    "status_filter": {
      "description": "runs only: succeeded/failed/running/cancelled/waiting/paused/skipped/suspended.",
      "type": "string",
      "default": ""
    },
    "minutes_ago": {
      "description": "runs only. Default 1440 (last 24h). Max 43200.",
      "type": "integer",
      "default": 1440
    },
    "max_records": {
      "description": "1–250.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The exact description says to read docs://server_logic_guide for cloud-flow list/detail/run modes and filters. |

## When To Use

- List Power Automate cloud flows filtered by status (active/draft/suspended/all), name substring, or owner substring.
- Inspect one flow's metadata together with its last 5 runs (`flow_id` + `action='list'`).
- Pull extended run history for a flow with `action='runs'`, narrowing by `status_filter` (e.g. failed) and a `minutes_ago` window to debug failures.
- Distinguish cloud flows from classic workflows — category 5 only; category 0 belongs to get_workflows.

## Notes

- `action` must be `list` or `runs`; `runs` requires a `flow_id`, and both `status` and `status_filter` are validated with `[Error]`/`[Hint]` for unknown values.
- `status` defaults to `active` — an org whose flows are all Draft returns 0; pass `status='all'` when unsure.
- `owner_filter` is applied client-side (owner is polymorphic user/team), paging through every result page so matches on later pages are not dropped; `name_filter` filters server-side.
- Runs mode: `minutes_ago` is clamped to 1-43200 (default 1440), `max_records` to 1-250; `runSummary` always reports counts for all 9 statuses (succeeded...notSpecified) and 0 runs is a success, not an error.
- Read-only; a `flow_id` that is not a GUID or does not resolve to a cloud flow returns `[Error] Cloud flow '...' not found (or not a cloud flow).` with a hint to list mode.

## Example

```json
{
  "flow_id": "4ffa33c2-c12e-ed11-9db1-0022482aea7b",
  "action": "runs",
  "status_filter": "failed",
  "minutes_ago": 1440
}
```

## Output

Success returns structured `GetFlowsResult` JSON: `action` (list/detail/runs), `totalCount`, plus `flows[]` (workflowId, name, status, owner, isManaged, modifiedOn — detail adds description/createdOn/uniqueName/modifiedBy), `runs[]` (flowSessionId, startedOn, completedOn, status, duration, errorCode, errorMessage, triggerType), and `runSummary` in runs mode; `summary` starts with `[Success]`, e.g. `[Success] Integrated Search API trigger flow (last 24h): 0 runs.`
Errors return `[Error]` plus `[Hint]` — invalid action/status/status_filter, missing flow_id for runs, or a not-found flow.

## Prompt Examples

- "Show me how to use `get_flows` to find every failed run of my order-sync flow in the last 24 hours."
- "Use `get_flows` to list all suspended cloud flows and their owners."
- "Check the run history of this flow with `get_flows` and summarize what I should do next."

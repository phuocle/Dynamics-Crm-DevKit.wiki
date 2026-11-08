## Summary

| Field | Value |
|---|---|
| Tool name | `get_workflows` |
| MCP title | `List classic workflows` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetWorkflowsTool.cs` |
| Estimated token count | `~2462 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Classic workflows (background async + realtime sync) for a Dataverse entity. workflow_id empty = list; set = detail. Classic only.

WHEN TO USE:
- Check if a field triggers any workflow (trigger_field + entity_name)
- Find synchronous workflows (mode='realtime'; Pre-op can cancel/rollback)
- Inspect workflow triggers and execution metadata before refactoring/disabling

For workflow and related server-logic inspection modes, read docs://server_logic_guide.

RELATED TOOLS:
- get_business_process_flows → BPF definitions + stages
- get_business_rules → client-side business rules
- get_flows → Power Automate cloud flows + run history
- get_system_jobs → workflow execution results (asyncoperation)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `workflow_id` | `string` | No | `""` | GUID → detail. Empty = list. |
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name (e.g. 'Account' or 'account'). Empty = all. |
| `mode` | `string` | No | `""` | 'background' / 'realtime'. Empty = both. |
| `status` | `string` | No | `"active"` | 'active' / 'draft' / 'all'. Default: active. |
| `trigger_field` | `string` | No | `""` | Update trigger field Display Name or logical name when entity_name is set; otherwise contains filter. |
| `name_filter` | `string` | No | `""` | Name contains. 1 match → auto-detail. |
| `max_records` | `integer` | No | `50` | Max 250. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "workflow_id": {
      "description": "GUID → detail. Empty = list.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity Display Name or logical name (e.g. 'Account' or 'account'). Empty = all.",
      "type": "string",
      "default": ""
    },
    "mode": {
      "description": "'background' / 'realtime'. Empty = both.",
      "type": "string",
      "default": ""
    },
    "status": {
      "description": "'active' / 'draft' / 'all'. Default: active.",
      "type": "string",
      "default": "active"
    },
    "trigger_field": {
      "description": "Update trigger field Display Name or logical name when entity_name is set; otherwise contains filter.",
      "type": "string",
      "default": ""
    },
    "name_filter": {
      "description": "Name contains. 1 match → auto-detail.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "Max 250.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The tool description says: for workflow and related server-logic inspection modes, read docs://server_logic_guide — it documents the list/detail modes and filter semantics used here. |

## When To Use

- Check whether any classic workflow reacts to a given field update by combining `entity_name` with `trigger_field`.
- Find synchronous (realtime) workflows whose Pre-stage steps can cancel or roll back the transaction — `mode='realtime'`.
- Review triggers, scope, run-as, and on-demand flags before refactoring or deactivating legacy workflows.
- Decompile one workflow's XAML into readable steps, assignments, and dependencies with `workflow_id` (or a `name_filter` that matches exactly one).
- Separate classic workflows from BPFs, business rules, and Power Automate flows, which are covered by the related tools.

## Notes

- `workflow_id` set switches to detail mode: the workflow XAML is decompiled into `workflowText` plus `steps` (with assignment ASTs), `dependencies` (readFields, writtenEntities, customActivities, childWorkflows, invokedActions), `parseIssues`, and `xamlParseStatus` (full/partial). Only Classic Workflows (category=0) and Custom Actions (category=3) are visible — BPF and modern flow IDs return a not-found error.
- List mode defaults to active only; `status` accepts active/draft/all and `mode` accepts background/realtime, with invalid values returning the accepted list in the hint; `max_records` is clamped to 1-250 (default 50).
- `trigger_field` is resolved display-name-first against the entity and filtered server-side (like on `triggeronupdateattributelist`), so a match on a later page is never lost; `name_filter` matching exactly one workflow auto-switches to detail mode.
- Ambiguous `entity_name`/`trigger_field` resolutions return the candidates in `[Detail]` `entityMatches`; list results also include a `counts` block (background/realtime, onDemand, subprocess, active/draft).
- Detail adds `category`, `createdBy`/`createdOn`, and `isCustomizable`; the placeholder description "Click to add description" is stripped. Read-only; errors follow the `[Error]`/`[Hint]` convention.

## Example

```json
{
  "entity_name": "account",
  "trigger_field": "statecode",
  "status": "all"
}
```

## Output

- List mode returns `mode=list` with `totalCount`, echoed filters, a `counts` block, and `workflows[]` entries (`triggerOnCreate`/`triggerOnDelete`/`triggerOnUpdateFields`, `mode`, `scope`, `runAs`, `state`/`status`, `owner`, `modifiedOn`); the summary line is prefixed `[Success]`, e.g. `[Success] 3 all classic workflows on account (trigger: statecode).`
- Detail mode returns `mode=detail` with one entry including `category`, `xamlParseStatus`, `workflowText`, `steps`, `dependencies`, and `parseIssues`; the summary ends with `XAML: full/partial.`
- Errors return `IsError=true` with `[Error]`/`[Hint]`: invalid mode/status values, non-GUID or not-found `workflow_id`, unresolvable or ambiguous `entity_name`/`trigger_field`.

## Prompt Examples

- "Show me how to use `get_workflows` to see which workflows fire when the account statecode changes."
- "Use `get_workflows` to decompile the When Account Created workflow into readable steps."
- "Check the classic workflows on contact with `get_workflows` and summarize what I should do next."

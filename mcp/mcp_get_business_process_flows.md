## Summary

| Field | Value |
|---|---|
| Tool name | `get_business_process_flows` |
| MCP title | `List business process flows and stages` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetBusinessProcessFlowsTool.cs` |
| Estimated token count | `~771 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List Business Process Flow definitions or inspect one BPF and its stage definitions.

WHEN TO USE:
- Inspect stage categories and primary entities for a BPF
- Find BPFs bound to an entity (entity_name filter)
- Resolve BPF unique/logical name for the auto-created entity

For BPF and related server-logic inspection modes, read docs://server_logic_guide.

RELATED TOOLS:
- get_workflows → classic workflow definitions (background async + realtime sync)
- get_business_rules → client-side business rules
- get_flows → Power Automate cloud flows
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `bpf_id` | `string|null` | No | `null` | GUID -> detail. Empty = list. |
| `bpf_name` | `string|null` | No | `null` | Name contains. 1 match -> auto-detail. Omit or pass null to list all. |
| `entity_name` | `string|null` | No | `null` | Primary entity filter, Display Name or logical name (e.g. 'Lead' or 'lead'). |
| `status` | `string` | No | `"all"` | Filter by state: 'active' (Draft hidden), 'draft' (only Draft), or 'all' (no filter). Default 'all' returns every BPF regardless of state. |
| `include_stages` | `boolean` | No | `false` | List only. Detail always includes. |
| `max_records` | `integer` | No | `50` | 1-250. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "bpf_id": {
      "description": "GUID -> detail. Empty = list.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "bpf_name": {
      "description": "Name contains. 1 match -> auto-detail. Omit or pass null to list all.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "Primary entity filter, Display Name or logical name (e.g. 'Lead' or 'lead').",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "status": {
      "description": "Filter by state: 'active' (Draft hidden), 'draft' (only Draft), or 'all' (no filter). Default 'all' returns every BPF regardless of state.",
      "type": "string",
      "default": "all"
    },
    "include_stages": {
      "description": "List only. Detail always includes.",
      "type": "boolean",
      "default": false
    },
    "max_records": {
      "description": "1-250.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The exact description says to read docs://server_logic_guide for BPF and related server-logic inspection modes and filters. |

## When To Use

- List all BPF definitions with name, unique name, primary entity, status, owner, managed state, and stage counts.
- Find the BPFs bound to a specific entity by filtering with `entity_name` (Display Name or logical name).
- Inspect one BPF's stages in visual designer order — stage name, category (Qualify, Develop, Propose, Close, Identify, Research, Resolve, Approval), and per-stage primary entity.
- Resolve a BPF's unique name for its auto-created tracking entity via detail mode.

## Notes

- A `bpf_name` that matches exactly 1 BPF auto-switches to detail mode; zero matches is an `[Error]` (not an empty success) so callers can distinguish "no such BPF" from a filter that legitimately returned nothing.
- `status` defaults to `'all'` (unlike most inspection tools); `active` hides drafts, `draft` returns only drafts, anything else is rejected with a hint listing accepted values.
- `max_records` is clamped to 1-250; with an `entity_name` filter the tool scans every matching BPF page (no top cap) because `primaryentity` cannot be filtered in FetchXML, preventing dropped matches.
- `entity_name` is resolved Display Name first; an unresolvable name returns `[Error]` with a hint to use get_tables. Stages are ordered from the workflow's clientdata visual sequence, falling back to stage name.
- Read-only; detail mode always includes `stages[]`, list mode only with `include_stages=true` (then every BPF exposes a `stages` field, even if empty).

## Example

```json
{
  "bpf_name": "AccountBPF"
}
```

## Output

Success returns structured `GetBpfsResult` JSON: `mode` (list/detail), `totalCount`, `entityName` (when filtered), and either `bpfs[]` (workflowId, name, uniqueName, primaryEntity, status, businessProcessType, isManaged, stageCount, ...) or a single `bpf` entry with `stages[]` (stageId, stageName, stageCategory, primaryEntity); `summary` starts with `[Success]`, e.g. `[Success] BPF 'AccountBPF': 2 stages.`
Errors return `[Error]` plus `[Hint]` — invalid status, non-GUID bpf_id, unmatched bpf_name, or unresolvable entity_name.

## Prompt Examples

- "Show me how to use `get_business_process_flows` to list every business process flow bound to the lead table."
- "Use `get_business_process_flows` to inspect the stages of our account qualification flow."
- "Check which BPFs exist for contact with `get_business_process_flows` and summarize what I should do next."

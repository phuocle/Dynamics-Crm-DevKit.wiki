## Summary

| Field | Value |
|---|---|
| Tool name | `get_business_rules` |
| MCP title | `List business rules for an entity` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetBusinessRulesTool.cs` |
| Estimated token count | `~1987 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Business rules (client-side logic) for an entity. rule_id empty = list; set = detail (DSL steps decompiled from XAML). Rules run BEFORE form JS. Scope 'Entity' = all forms.

WHEN TO USE:
- Inspect a business rule's conditions and actions before refactoring or disabling it
- Find business rules bound to an entity (entity_name filter)
- Check if a field is referenced in any client-side rule logic

For business-rule and related server-logic inspection modes, read docs://server_logic_guide.

RELATED TOOLS:
- get_workflows → classic workflow definitions (background async + realtime sync)
- get_messages → legacy workflow Custom Actions (category=3) + SDK messages
- manage_custom_api (action='list' or 'detail') → modern Custom API definitions
- get_business_process_flows → BPF definitions + stages
- manage_record(action='read', columns='xaml') → raw XAML when parse is incomplete
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Entity display name, logical name, or schema name. |
| `rule_id` | `string` | No | `""` | GUID. Empty = list mode; set with entity_name = detail mode. |
| `status` | `string` | No | `""` | Lifecycle filter: active, draft, inactivedraft, or canceled. Empty = all. |
| `max_records` | `integer` | No | `50` | Default 50. <=0 falls back to 50. Ignored in detail mode. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Entity display name, logical name, or schema name.",
      "type": "string",
      "default": ""
    },
    "rule_id": {
      "description": "GUID. Empty = list mode; set with entity_name = detail mode.",
      "type": "string",
      "default": ""
    },
    "status": {
      "description": "Lifecycle filter: active, draft, inactivedraft, or canceled. Empty = all.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "Default 50. <=0 falls back to 50. Ignored in detail mode.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The exact description says to read docs://server_logic_guide for business-rule and related server-logic inspection modes. |

## When To Use

- List the business rules bound to an entity with name, scope, status, and last modified date.
- Decompile one rule's XAML into readable DSL steps (conditions, If/Else branches, actions such as SetDisplayMode/SetValue) before refactoring or disabling it.
- Check whether a field is referenced in any client-side rule logic — rules run BEFORE form JS, so they can hide or lock controls first.
- Verify a rule's scope (`'Entity'` scope applies to all forms) and lifecycle status from list mode.

## Notes

- `entity_name` is required for both list and detail modes and is resolved Display Name first; an unresolvable name returns `[Error]` with a hint to use get_tables.
- Detail mode validates the target: the record must be a workflow of category 2 (a BPF or classic workflow GUID is rejected with a hint to get_workflows / get_business_process_flows), and it must belong to `entity_name` — a mismatch is an error naming the rule's primary entity.
- `status` accepts active/draft/inactivedraft/canceled; anything else is rejected. `max_records` values <= 0 fall back to 50 and are ignored in detail mode.
- The summary line reports `xamlParseStatus`; when decompilation is incomplete, fall back to `manage_record(action='read', columns='xaml')` for the raw XAML.
- Read-only; the `ruleText` field renders the decompiled steps as indented pseudo-code (`IF ... LOCK ... ELSE ...`).

## Example

```json
{
  "entity_name": "account",
  "status": "active"
}
```

## Output

Success returns structured `GetBusinessRulesResult` JSON: `mode` (list/detail), `entityName`, `count`, and either `rules[]` (ruleId, name, scope, status, modifiedOn) or a `rule` detail object with `steps[]` (nested branches and arguments), `ruleText`, `xamlParseStatus`, and audit fields; `summary` starts with `[Success]`, e.g. `[Success] business rules for 'chat': 8 found.` or `[Success] Business rule 'Lock Linked By': 3 steps [xamlParseStatus=complete].`
Errors return `[Error]` plus `[Hint]` — invalid status, non-GUID rule_id, not-found, wrong category, or entity mismatch.

## Prompt Examples

- "Show me how to use `get_business_rules` to find every business rule that locks fields on the account form."
- "Use `get_business_rules` to decompile the default-value rule on opportunity before I change it."
- "Check whether the creditlimit field is controlled by a business rule with `get_business_rules` and summarize what I should do next."

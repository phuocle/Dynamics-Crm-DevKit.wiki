## Summary

| Field | Value |
|---|---|
| Tool name | `get_messages` |
| MCP title | `List SDK messages and custom actions` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetMessagesTool.cs` |
| Estimated token count | `~2253 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List SDK messages and legacy workflow Custom Actions, or inspect one message/action in detail.

WHEN TO USE:
- Discover available SDK messages for an entity before writing plugin registration
- Inspect a legacy Custom Action's input/output parameters from XAML
- Inspect a Custom Action's decompiled steps and dependencies
- Check plugin step count registered on a specific message

MIGRATION RULE (STRICT): Inspect and convert ONE custom action at a time in detail mode. Never batch-convert actions.

RELATED TOOLS:
- manage_custom_api (action='list' or 'detail') → modern Custom API definitions (replaces Custom Actions)
- get_plugins → plugin assemblies/types/steps registered on these messages
- get_workflows → classic workflow definitions (background + realtime)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `"none"` | Entity Display/logical name. 'none'/empty = global. Ignored in detail mode. |
| `message_name` | `string` | No | `""` | Message/Action name → detail mode. Empty = list mode. |
| `include_custom_actions` | `boolean` | No | `true` | List: include Custom Actions. false = SDK only. Ignored in detail mode. |
| `max_records` | `integer` | No | `100` | List: maximum 1-500 names per category. Default 100. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Entity Display/logical name. 'none'/empty = global. Ignored in detail mode.",
      "type": "string",
      "default": "none"
    },
    "message_name": {
      "description": "Message/Action name → detail mode. Empty = list mode.",
      "type": "string",
      "default": ""
    },
    "include_custom_actions": {
      "description": "List: include Custom Actions. false = SDK only. Ignored in detail mode.",
      "type": "boolean",
      "default": true
    },
    "max_records": {
      "description": "List: maximum 1-500 names per category. Default 100.",
      "type": "integer",
      "default": 100
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Discover which SDK messages an entity supports (Create, Assign, GrantAccess, ...) before writing plugin registration steps.
- List legacy workflow Custom Actions next to SDK messages for an entity or globally, with modern Custom APIs excluded.
- Inspect one message or Custom Action in detail: input/output parameters parsed from XAML, decompiled steps, and dependencies.
- Check how many plugin steps are registered on a specific message and which entities it supports.

## Notes

- Setting `message_name` switches to detail mode (entity_name ignored); resolution tries SDK message first, then Custom Action by name/uniquename (publisher prefix tolerated); not-found returns `[Error]` with a hint to list mode.
- List scope: `entity_name` or the default `'none'`/empty means global; an unresolvable entity name returns `[Error]` with a hint to use get_tables.
- `include_custom_actions=false` returns SDK messages only; `max_records` (1-500, default 100) applies per category — SDK messages and custom actions are each capped separately.
- XAML parameters skip internal framework arguments (InputEntities/CreatedEntities); types are simplified (x:String → String) and direction is In/Out/InOut; detail output includes `xamlParseStatus` and `parseIssues` when decompilation is partial.
- MIGRATION RULE (STRICT): inspect and convert ONE custom action at a time in detail mode — never batch-convert actions.

## Example

```json
{
  "entity_name": "account",
  "max_records": 10
}
```

## Output

Success returns structured `GetMessagesResult` JSON — list mode: `mode`, `scope`, `sdkMessageCount`/`customActionCount`, and `sdkMessages[]`/`customActions[]` name lists; SDK detail: `messageDetail` (messageId, name, isActive, isCustomAction, availability, supportedEntities, pluginStepCount); Custom Action detail: `actionDetail` (workflowId, name, uniqueName, scope, status, isManaged, isCustomizable, inputParameters[], outputParameters[], pluginStepCount, xamlParseStatus, parseIssues, dependencies, steps); `summary` starts with `[Success]`, e.g. `[Success] account: 11 messages (10 SDK, 1 custom actions).`
Errors return `[Error]` plus `[Hint]` for unknown message_name or unresolvable entity_name.

## Prompt Examples

- "Show me how to use `get_messages` to see which SDK messages I can register plugin steps on for the quote entity."
- "Use `get_messages` to inspect the input and output parameters of my legacy custom action before migrating it."
- "Check plugin steps registered on the Create message with `get_messages` and summarize what I should do next."

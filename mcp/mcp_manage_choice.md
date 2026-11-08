## Summary

| Field | Value |
|---|---|
| Tool name | `manage_choice` |
| MCP title | `Manage global option sets (choices)` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageChoiceTool.cs` |
| Estimated token count | `~973 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage GLOBAL option sets (choices). Actions: 'list', 'detail' (read-only) | 'create', 'update' (mutations). For local picklists → manage_column. solution_name is REQUIRED for create and label-only add_options — ask the user if missing, never guess. If needsWait=true, wait pollAfterSeconds before detail.

WHEN TO USE:
- Create a global choice with options, or update options (add/rename/remove/recolor), display name, description
- Inspect a global choice before binding it to a column

RELATED TOOLS:
- manage_column → local picklists; bind a global choice to a column
- get_tables → see which columns use a choice
- publish_customizations → batch publish after multiple metadata changes
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update'. |
| `optionset_name` | `string` | No | `""` | Logical or display name. Required: detail/update. Optional: create (auto-derived). Display Name matched first. |
| `display_name` | `string` | No | `""` | Required: create. Optional: update (rename). For list, prefer filter=. |
| `filter` | `string` | No | `""` | 'list' only. Contains filter on logical+display name. |
| `description` | `string` | No | `""` | Optional: create/update. Localized description. |
| `options` | `string` | No | `""` | 'create' only. 'Draft;Confirmed' (auto-value) or 'value:label'. solution_name required. |
| `add_options` | `string` | No | `""` | 'update' only. 'NewLabel' (needs solution_name) or 'value:label'. Existing labels skipped. |
| `update_options` | `string` | No | `""` | 'update' only. 'OldLabel:NewLabel;...' pairs. |
| `remove_options` | `string` | No | `""` | 'update' only. 'Label1,Label2'. IRREVERSIBLE. |
| `solution_name` | `string` | No | `""` | Required: create + label-only add_options. Solution unique/display name. |
| `option_colors` | `string` | No | `""` | Optional: create/update. 'Label:#RRGGBB;...' or 'value:#RRGGBB;...'. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update'.",
      "type": "string",
      "default": ""
    },
    "optionset_name": {
      "description": "Logical or display name. Required: detail/update. Optional: create (auto-derived). Display Name matched first.",
      "type": "string",
      "default": ""
    },
    "display_name": {
      "description": "Required: create. Optional: update (rename). For list, prefer filter=.",
      "type": "string",
      "default": ""
    },
    "filter": {
      "description": "'list' only. Contains filter on logical+display name.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Optional: create/update. Localized description.",
      "type": "string",
      "default": ""
    },
    "options": {
      "description": "'create' only. 'Draft;Confirmed' (auto-value) or 'value:label'. solution_name required.",
      "type": "string",
      "default": ""
    },
    "add_options": {
      "description": "'update' only. 'NewLabel' (needs solution_name) or 'value:label'. Existing labels skipped.",
      "type": "string",
      "default": ""
    },
    "update_options": {
      "description": "'update' only. 'OldLabel:NewLabel;...' pairs.",
      "type": "string",
      "default": ""
    },
    "remove_options": {
      "description": "'update' only. 'Label1,Label2'. IRREVERSIBLE.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Required: create + label-only add_options. Solution unique/display name.",
      "type": "string",
      "default": ""
    },
    "option_colors": {
      "description": "Optional: create/update. 'Label:#RRGGBB;...' or 'value:#RRGGBB;...'.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Create a global choice whose integer option values come from the solution publisher's option value prefix, with optional colors.
- Add, rename, remove, or recolor options on an existing global choice, or change its display name and description.
- Inspect a global choice (`list`/`detail`) to review its options and colors before binding it to a column with `manage_column`.

## Notes

- `solution_name` is mandatory for `create` and for label-only `add_options` (auto values need the publisher's `customizationoptionvalueprefix`) — ask the user, never guess; `optionset_name` must start with the publisher prefix or is auto-derived from the display name.
- `create` fails fast when a choice with the same name or display name already exists (use `update`) and retries automatically on metadata lock contention.
- `update` validates every label against the current options before applying anything: labels not found abort the call, existing labels in `add_options` are skipped (reported as already existed), and duplicate option values are rejected.
- `remove_options` is IRREVERSIBLE (`DeleteOptionValue`); Dataverse publishes removals automatically, while other changes publish via PublishXml and set `needsWait=true` — wait about 15 seconds before reading back.
- After a mutation the tool waits and re-reads the metadata to verify the change; unverifiable updates return an error asking you to re-check with `detail` and retry.
- Dry-run previews the add/rename/remove/color plan for `create` and `update` without touching metadata.

## Example

```json
{
  "action": "create",
  "display_name": "Project Phase",
  "options": "Draft;Confirmed;Paid",
  "solution_name": "all_in_one"
}
```

## Output

Success returns structured JSON (`ManageChoiceResult`) with `action`, `optionSetName`, `displayName`, `optionCount`, `options[]` (`value`/`label`/`color`), `optionsAdded`/`optionsAlreadyExisted`/`optionsRenamed`/`optionsRemoved`/`optionsColored` lists for updates, `published`, and `needsWait`; the first summary line is `[Success]`. Errors return `[Error]` with a `[Hint]` for missing `solution_name`, a publisher-prefix mismatch, invalid option formats, labels not found, and name collisions.

## Prompt Examples

- "Show me how to use `manage_choice` to add two new options to my global fulfillment status choice."
- "Use `manage_choice` to create a global Project Phase choice with Draft, Confirmed, and Paid."
- "Check which options the priority global choice exposes with `manage_choice` and summarize what I should do next."

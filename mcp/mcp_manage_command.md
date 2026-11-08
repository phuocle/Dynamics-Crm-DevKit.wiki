## Summary

| Field | Value |
|---|---|
| Tool name | `manage_command` |
| MCP title | `Manage modern command bar buttons (appaction) — ONLY for explicitly modern/Power Fx requests` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageCommandTool.cs` |
| Estimated token count | `~1649 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage modern model-driven app command bar appactions, including buttons, dropdowns, split buttons, visibility and enable rules. Use only for explicitly modern/Power Fx/command designer requests; for classic or generic ribbon buttons use manage_ribbon. When in doubt → manage_ribbon.

Commands are app-scoped (the same entity has different commands per app). origin=default excludes auto-migrated commands. hide/show on an OOB command creates an app-scoped override row; showing an OOB command again deletes the override. create, update and hide/show auto-publish the affected entity so changes are visible immediately; flyout/split operations do not publish — call publish_customizations afterward if changes are not visible. If an error identifies a classic ribbon button, stop and report it. Entity, app and web-resource names resolve display name first, then logical/unique/schema; ambiguous matches require disambiguation.

Actions and their parameters cover list/detail/create/update/hide/show and flyout/split operations. Use include_rules or include_children to inspect related records.

WHEN TO USE:
- Add/update modern command bar buttons in MDA (Power Fx / appaction only)
- Hide/show OOB or custom commands in a specific app
- Inspect appactionrule visibility/enable rules (include_rules=true)

RELATED TOOLS:
- manage_ribbon → classic/legacy RibbonDiffXml buttons (NOT modern appaction)
- manage_app → app module metadata (commands are app-scoped)
- get_tables → entity logical/display names for entity_name
- publish_customizations → publish after flyout/split item changes (create/update/hide/show already auto-publish)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | list/detail/create/update/hide/show/add_flyout/update_flyout/add_flyout_item/remove_flyout_item/add_split_button/update_split_button. |
| `command_id` | `string` | No | `""` | appaction GUID. Required for update, update_flyout, update_split_button, and remove_flyout_item. For detail use command_id or label with entity_name and location; hide/show also support label-based lookup. |
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name. Required: create. |
| `location` | `string` | No | `""` | form/main_grid/sub_grid/associated_grid/quick_form/global_header/dashboard. Required: create. |
| `app_id` | `string` | No | `""` | App module GUID. Required: create (or app_name). |
| `label` | `string` | No | `""` | Button label. Required: create. |
| `onclick_type` | `string` | No | `""` | none/javascript/formula. Default 'none'. |
| `javascript_webresource` | `string` | No | `""` | WR name or GUID for onclick. |
| `javascript_function` | `string` | No | `""` | Handler (e.g. 'Namespace.fn'). |
| `font_icon` | `string` | No | `""` | Icon name (e.g. 'SalesPlaybook'). 'none' = clear. |
| `icon_webresource` | `string` | No | `""` | Icon WR name/GUID. 'none' = clear. |
| `tooltip_title` | `string` | No | `""` | Tooltip title for create/update and flyout/split button create/update. |
| `tooltip_description` | `string` | No | `""` | Tooltip description for create/update and flyout/split button create/update. |
| `sequence` | `integer` | No | `0` | Order. Default 100 on create. |
| `hidden` | `boolean` | No | `false` | Initial hidden state for create, add_flyout, or add_split_button. add_flyout_item creates a visible item. For existing commands use action='hide' or 'show'. |
| `app_name` | `string` | No | `""` | MDA name contains. |
| `origin` | `string` | No | `""` | default/migrated/enhanced_migrated/all. |
| `action_type` | `string` | No | `""` | javascript/formula/none filter. |
| `name_filter` | `string` | No | `""` | Command name contains. |
| `include_rules` | `boolean` | No | `false` | Add appactionrule records. |
| `include_children` | `boolean` | No | `false` | Dropdown/split items. |
| `max_records` | `integer` | No | `50` | 1–500. |
| `items` | `string` | No | `""` | add_flyout/add_split_button: non-empty JSON array serialized as a string. Each item requires label; optional string fields: onclick_type (none/javascript/formula), javascript_webresource, javascript_function, sequence (integer encoded as a JSON string, e.g. "10000"). Omitted or invalid sequence defaults to item order in steps of 10000. |
| `flyout_command_id` | `string` | No | `""` | GUID of Dropdown or Split Button. Required: add_flyout_item. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "list/detail/create/update/hide/show/add_flyout/update_flyout/add_flyout_item/remove_flyout_item/add_split_button/update_split_button.",
      "type": "string",
      "default": ""
    },
    "command_id": {
      "description": "appaction GUID. Required for update, update_flyout, update_split_button, and remove_flyout_item. For detail use command_id or label with entity_name and location; hide/show also support label-based lookup.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity Display Name or logical name. Required: create.",
      "type": "string",
      "default": ""
    },
    "location": {
      "description": "form/main_grid/sub_grid/associated_grid/quick_form/global_header/dashboard. Required: create.",
      "type": "string",
      "default": ""
    },
    "app_id": {
      "description": "App module GUID. Required: create (or app_name).",
      "type": "string",
      "default": ""
    },
    "label": {
      "description": "Button label. Required: create.",
      "type": "string",
      "default": ""
    },
    "onclick_type": {
      "description": "none/javascript/formula. Default 'none'.",
      "type": "string",
      "default": ""
    },
    "javascript_webresource": {
      "description": "WR name or GUID for onclick.",
      "type": "string",
      "default": ""
    },
    "javascript_function": {
      "description": "Handler (e.g. 'Namespace.fn').",
      "type": "string",
      "default": ""
    },
    "font_icon": {
      "description": "Icon name (e.g. 'SalesPlaybook'). 'none' = clear.",
      "type": "string",
      "default": ""
    },
    "icon_webresource": {
      "description": "Icon WR name/GUID. 'none' = clear.",
      "type": "string",
      "default": ""
    },
    "tooltip_title": {
      "description": "Tooltip title for create/update and flyout/split button create/update.",
      "type": "string",
      "default": ""
    },
    "tooltip_description": {
      "description": "Tooltip description for create/update and flyout/split button create/update.",
      "type": "string",
      "default": ""
    },
    "sequence": {
      "description": "Order. Default 100 on create.",
      "type": "integer",
      "default": 0
    },
    "hidden": {
      "description": "Initial hidden state for create, add_flyout, or add_split_button. add_flyout_item creates a visible item. For existing commands use action='hide' or 'show'.",
      "type": "boolean",
      "default": false
    },
    "app_name": {
      "description": "MDA name contains.",
      "type": "string",
      "default": ""
    },
    "origin": {
      "description": "default/migrated/enhanced_migrated/all.",
      "type": "string",
      "default": ""
    },
    "action_type": {
      "description": "javascript/formula/none filter.",
      "type": "string",
      "default": ""
    },
    "name_filter": {
      "description": "Command name contains.",
      "type": "string",
      "default": ""
    },
    "include_rules": {
      "description": "Add appactionrule records.",
      "type": "boolean",
      "default": false
    },
    "include_children": {
      "description": "Dropdown/split items.",
      "type": "boolean",
      "default": false
    },
    "max_records": {
      "description": "1–500.",
      "type": "integer",
      "default": 50
    },
    "items": {
      "description": "add_flyout/add_split_button: non-empty JSON array serialized as a string. Each item requires label; optional string fields: onclick_type (none/javascript/formula), javascript_webresource, javascript_function, sequence (integer encoded as a JSON string, e.g. \"10000\"). Omitted or invalid sequence defaults to item order in steps of 10000.",
      "type": "string",
      "default": ""
    },
    "flyout_command_id": {
      "description": "GUID of Dropdown or Split Button. Required: add_flyout_item.",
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

- Add a modern command bar button (JavaScript or Power Fx onclick) to a specific model-driven app surface with `action='create'`.
- Hide or show OOB or custom commands in one app without touching the other apps that surface the same entity.
- Build dropdowns and split buttons with `add_flyout`/`add_split_button` plus item operations, using `items` JSON.
- Inspect commands with ribbon-style OOB + custom detection, including visibility/enable rules (`include_rules=true`) and dropdown/split children (`include_children=true`).

## Notes

- Use only for explicitly modern/Power Fx/command-designer requests; classic or generic ribbon buttons belong to `manage_ribbon` — when an error identifies a classic ribbon button (custom ones live in the `devkit_ribbon` solution), stop and report it instead of forcing the call.
- Commands are app-scoped: the same entity can expose different commands per app; entity, app, and web-resource names resolve Display Name first and ambiguous matches are returned for disambiguation.
- `create`, `update`, `hide`, and `show` auto-publish the affected entity so changes are visible immediately; flyout/split operations do not publish — call `publish_customizations` afterward if changes are not visible.
- `hide` on an OOB command creates an `Mscrm.*` appaction override row that copies the OOB template (icon, sequence, onclick type); `show` on an OOB command deletes that override row; showing an OOB command with no override is a no-op Success.
- Label-based `detail`/`hide`/`show` support fuzzy lookup (label + entity + location); `list` supports `origin` (default excludes auto-migrated commands), `action_type`, and `name_filter`; there is no dry-run path in this tool.

## Example

```json
{
  "action": "create",
  "entity_name": "account",
  "location": "main_grid",
  "app_name": "Order MCP App",
  "label": "Flag Account",
  "onclick_type": "javascript",
  "javascript_webresource": "all_/commands/accountCommands.js",
  "javascript_function": "DevKit.Account.flag"
}
```

## Output

Success returns structured JSON (`ManageCommandResult`): `list` returns per-command entries (name, label, location, type, origin, onClick and visibility details, plus rules/children when requested); `create`/`update`/`hide`/`show` return the mutation result and confirm that the entity was published; the first summary line is `[Success]`. Errors return `[Error]` with a `[Hint]` for missing action/parameters, invalid GUIDs, ambiguous app or entity matches, and classic-ribbon misroutes.

## Prompt Examples

- "Show me how to use `manage_command` to add a JavaScript button to the account main grid."
- "Use `manage_command` to hide the out-of-box Activate button in my sales app only."
- "Check the visibility and enable rules of my custom command with `manage_command` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_commanding` |
| MCP title | `Manage Dataverse classic ribbon buttons and modern command bar actions` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageCommandingTool.cs` |
| Estimated token count | `~1346 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage Dataverse command bar buttons via classic RibbonDiffXml ('ribbon') or modern Power Fx appaction ('command').

CRITICAL ROUTING GUARDRAIL:
- DEFAULT to resource='ribbon' (classic RibbonDiffXml via devkit-ribbon solution) for ANY generic, classic, Ribbon Workbench, or JavaScript button request.
- Use resource='command' (modern appaction) ONLY when the user EXPLICITLY asks for modern command bar, Power Fx command, appaction, or Command Designer. When in doubt, use 'ribbon'.

RESOURCES & ACTIONS:
- 'ribbon': list | buttons | detail | update | undo
- 'command': list | detail | create | update | delete | undo | hide | show | add_flyout | update_flyout | add_flyout_item | remove_flyout_item | add_split_button | update_split_button

Optional read_instruction (name | sections):
- docs://instructions_for_manage_ribbon | sections: update=operation_contract
- docs://instructions_for_manage_command | sections: create, update, delete, dependencies_publishing, visibility, flyout_split
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'ribbon' (classic RibbonDiffXml — DEFAULT for buttons) or 'command' (modern Power Fx appaction ONLY when explicitly requested). |
| `action` | `string` | No | - | Action for the selected resource (ribbon: list\|buttons\|detail\|update\|undo; command: list\|detail\|create\|update\|delete\|undo\|hide\|show\|add_flyout\|update_flyout\|add_flyout_item\|remove_flyout_item\|add_split_button\|update_split_button). |
| `entity_name` | `string, null` | No | `null` | Entity Display or logical name (e.g. 'account'). |
| `id` | `string, null` | No | `null` | command only: appaction GUID (command_id). |
| `solution_name` | `string, null` | No | `null` | command only: unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Resource-specific JSON object. ribbon: {operations, ribbonxml}. command: {location, app_id, label, onclick_type, javascript_webresource, javascript_function, font_icon, icon_webresource, tooltip_title, tooltip_description, sequence, hidden, app_name, origin, action_type, name_filter, include_rules, include_children, max_records, items, flyout_command_id, scope, uniquename}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'ribbon' (classic RibbonDiffXml — DEFAULT for buttons) or 'command' (modern Power Fx appaction ONLY when explicitly requested).",
      "type": "string",
      "enum": [
        "ribbon",
        "command"
      ]
    },
    "action": {
      "description": "Action for the selected resource (ribbon: list|buttons|detail|update|undo; command: list|detail|create|update|delete|undo|hide|show|add_flyout|update_flyout|add_flyout_item|remove_flyout_item|add_split_button|update_split_button).",
      "type": "string",
      "enum": [
        "list",
        "buttons",
        "detail",
        "update",
        "undo",
        "create",
        "delete",
        "hide",
        "show",
        "add_flyout",
        "update_flyout",
        "add_flyout_item",
        "remove_flyout_item",
        "add_split_button",
        "update_split_button"
      ]
    },
    "entity_name": {
      "description": "Entity Display or logical name (e.g. 'account').",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "command only: appaction GUID (command_id).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "command only: unmanaged solution Display or unique name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Resource-specific JSON object. ribbon: {operations, ribbonxml}. command: {location, app_id, label, onclick_type, javascript_webresource, javascript_function, font_icon, icon_webresource, tooltip_title, tooltip_description, sequence, hidden, app_name, origin, action_type, name_filter, include_rules, include_children, max_records, items, flyout_command_id, scope, uniquename}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "operations": {
          "type": [
            "array",
            "string"
          ],
          "description": "ribbon update. RibbonDiffXml operations (optional guide: docs://instructions_for_manage_ribbon section 'operation_contract').",
          "items": {
            "type": "object",
            "description": "Operation parameters depend on the action.",
            "properties": {
              "action": {
                "type": "string",
                "description": "Operation to perform."
              }
            },
            "additionalProperties": true
          }
        },
        "ribbonxml": {
          "type": "string",
          "description": "ribbon update. Inline RibbonDiffXml or file path."
        },
        "backup_path": {
          "type": "string",
          "description": "ribbon or command undo. Path to the Envelope v2 backup file."
        },
        "location": {
          "type": "string",
          "description": "command. Command bar location such as Form, MainGrid, or SubGrid."
        },
        "app_id": {
          "type": "string",
          "description": "command. Model-driven app GUID."
        },
        "label": {
          "type": "string",
          "description": "command. Button label."
        },
        "onclick_type": {
          "type": "string",
          "description": "command. On-click implementation type."
        },
        "javascript_webresource": {
          "type": "string",
          "description": "command. JavaScript web resource name."
        },
        "javascript_function": {
          "type": "string",
          "description": "command. JavaScript function name."
        },
        "font_icon": {
          "type": "string",
          "description": "command. Font icon name."
        },
        "icon_webresource": {
          "type": "string",
          "description": "command. Icon web resource name."
        },
        "tooltip_title": {
          "type": "string",
          "description": "command. Tooltip title."
        },
        "tooltip_description": {
          "type": "string",
          "description": "command. Tooltip description."
        },
        "sequence": {
          "type": "integer",
          "description": "command. Position on the command bar."
        },
        "hidden": {
          "type": "boolean",
          "description": "command. Hide the command."
        },
        "app_name": {
          "type": "string",
          "description": "command. Model-driven app display or unique name."
        },
        "origin": {
          "type": "string",
          "description": "command list. Filter by command origin."
        },
        "action_type": {
          "type": "string",
          "description": "command list. Filter by action type."
        },
        "name_filter": {
          "type": "string",
          "description": "command list. Filter by command name."
        },
        "include_rules": {
          "type": "boolean",
          "description": "command. Include command rules.",
          "default": false
        },
        "include_children": {
          "type": "boolean",
          "description": "command. Include flyout children.",
          "default": false
        },
        "max_records": {
          "type": "integer",
          "description": "command list. Limit results.",
          "default": 50
        },
        "items": {
          "type": [
            "array",
            "string"
          ],
          "description": "command. Flyout and split button items.",
          "items": {
            "type": "object",
            "description": "Command item.",
            "properties": {
              "label": {
                "type": "string",
                "description": "Menu item label."
              },
              "onclick_type": {
                "type": "string",
                "description": "On-click implementation type."
              },
              "javascript_webresource": {
                "type": "string",
                "description": "JavaScript web resource name."
              },
              "javascript_function": {
                "type": "string",
                "description": "JavaScript function name."
              }
            },
            "additionalProperties": true
          }
        },
        "flyout_command_id": {
          "type": "string",
          "description": "command. Parent flyout command GUID."
        },
        "scope": {
          "type": "string",
          "description": "command. Command scope."
        },
        "uniquename": {
          "type": "string",
          "description": "command. Command unique name."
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

- Inspect, update, or undo classic Dataverse RibbonDiffXml buttons and customizations (`resource: "ribbon"`) — the DEFAULT choice for generic, classic, Ribbon Workbench, or JavaScript command bar requests.
- Inspect, create, update, hide, show, delete, undo, or manage flyout/split buttons on the modern Power Fx command bar (`appaction`) (`resource: "command"`) ONLY when the user explicitly requests modern command bar, Power Fx commands, `appaction`, or Command Designer.

## Notes

- Routing guardrail: always default to `resource: "ribbon"` unless modern command bar / Power Fx / `appaction` / Command Designer is explicitly requested.
- `ribbon` uses a dedicated `devkit-ribbon` solution workflow, inspects existing buttons via `list`/`buttons`/`detail`, edits via structured `payload.operations` or `payload.ribbonxml`, saves automatic backups, and supports `action: "undo"` with `payload.backup_path`.
- `command` supports `list`, `detail`, `create`, `update`, `delete`, `undo`, `hide`, `show`, `add_flyout`, `update_flyout`, `add_flyout_item`, `remove_flyout_item`, `add_split_button`, and `update_split_button`, with Envelope v2 backup + `undo` and MCP Elicitation on destructive deletes.
- Optional instruction guides via `read_instruction`: `docs://instructions_for_manage_ribbon` (section: `operation_contract`) and `docs://instructions_for_manage_command` (sections: `create`, `update`, `delete`, `dependencies_publishing`, `visibility`, `flyout_split`).
- Replaces the former standalone tools `manage_ribbon` and `manage_command`.

## Example

```json
{
  "resource": "ribbon",
  "action": "buttons",
  "entity_name": "account"
}
```

## Output

Returns a structured JSON object listing ribbon/command buttons, full detail XML or `appaction` definitions (with optional rules and flyout children), backup file paths, and publish/undo status.

## Prompt Examples

- "Use `manage_commanding` (`resource='ribbon'`) to list all classic command bar buttons on the `account` form."
- "Add a classic JavaScript ribbon button on `opportunity` that calls `Contoso.Opportunity.onApprove` using `manage_commanding`."
- "Inspect the modern Power Fx commands (`resource='command'`) on my `SalesHub` model-driven app with `manage_commanding`."

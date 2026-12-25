## Summary

| Field | Value |
|---|---|
| Tool name | `manage_commanding` |
| MCP title | `Manage Dataverse classic ribbon buttons and modern command bar actions` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageCommandingTool.cs` |
| Estimated token count | `~1604 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Dataverse command bar. DEFAULT to resource='ribbon' (classic RibbonDiffXml) for buttons, Ribbon Workbench and JS. Use resource='command' ONLY for explicit modern appaction, Power Fx command or Command Designer requests.
Before wiring JS, inspect the web resource and match handler and enable parameters exactly. Map parameters/enable_parameters/javascript_parameters explicitly. Pass [] for zero arguments.
- 'ribbon': list | buttons | detail | update | undo | rebuild_cache (entity ribbons & global ApplicationRibbon via entity_name='applicationribbon'; buttons, flyouts, tabs/groups/scaling, TabDisplayRules, Url actions, rules)
- 'command': list | detail | create | update | delete | revert | undo | hide | show | add_flyout | update_flyout | add_flyout_item | remove_flyout_item | add_split_button | update_split_button | set_visibility | create_rule | update_rule | delete_rule | create_group | update_group | reorder_group | delete_group
Optional read_instruction (name | sections):
- docs://instructions_for_manage_ribbon | sections: update=operation_contract, ribbon_js; ribbon_rules, ribbon_dependencies; dynamic_flyout
- docs://instructions_for_manage_command | sections: create, update, revert, delete; dependencies_publishing, visibility, flyout_split
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `entity_name` | `string | null` | No | `null` | Display/logical name. Global ribbon: applicationribbon (alias global) |
| `id` | `string | null` | No | `null` | command: appaction GUID |
| `solution_name` | `string | null` | No | `null` | command: unmanaged display/unique name |
| `payload` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "ribbon",
        "command"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "list",
        "buttons",
        "detail",
        "update",
        "undo",
        "rebuild_cache",
        "create",
        "delete",
        "revert",
        "hide",
        "show",
        "add_flyout",
        "update_flyout",
        "add_flyout_item",
        "remove_flyout_item",
        "add_split_button",
        "update_split_button",
        "set_visibility",
        "create_rule",
        "update_rule",
        "delete_rule",
        "create_group",
        "update_group",
        "reorder_group",
        "delete_group"
      ]
    },
    "entity_name": {
      "description": "Display/logical name. Global ribbon: applicationribbon (alias global)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "command: appaction GUID",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "command: unmanaged display/unique name",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "operations": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "action": {
                "type": "string",
                "enum": [
                  "add_button",
                  "update_button",
                  "hide_button",
                  "show_button",
                  "uncustomise_button",
                  "add_oob_enable_rule",
                  "remove_oob_enable_rule",
                  "add_split_button",
                  "update_split_button",
                  "add_flyout_static",
                  "update_flyout_static",
                  "add_flyout_dynamic",
                  "update_flyout_dynamic",
                  "hide_flyout_item",
                  "show_flyout_item",
                  "add_tab",
                  "update_tab",
                  "remove_tab",
                  "add_group",
                  "update_group",
                  "remove_group",
                  "set_scaling",
                  "set_tab_display_rule",
                  "add_tab_display_rule",
                  "remove_tab_display_rule"
                ]
              }
            },
            "additionalProperties": true,
            "description": "Operation parameters depend on the action."
          },
          "description": "ribbon update: see operation_contract"
        },
        "ribbonxml": {
          "type": "string",
          "description": "ribbon update: RibbonDiffXml/path"
        },
        "publish": {
          "type": "boolean",
          "description": "Batch: false then manage_admin publish once",
          "default": true
        },
        "backup_path": {
          "type": "string",
          "description": "undo: v2 file"
        },
        "expected_version": {
          "type": "string",
          "description": "command update: appaction versionnumber guard"
        },
        "location": {
          "type": "string",
          "description": "command",
          "enum": [
            "form",
            "main_grid",
            "sub_grid",
            "associated_grid",
            "quick_form",
            "global_header",
            "dashboard"
          ]
        },
        "app_id": {
          "type": "string",
          "description": "command: app GUID"
        },
        "label": {
          "type": "string",
          "description": "command"
        },
        "onclick_type": {
          "type": "string",
          "description": "command",
          "enum": [
            "none",
            "javascript",
            "formula"
          ]
        },
        "javascript_webresource": {
          "type": "string"
        },
        "javascript_function": {
          "type": "string"
        },
        "javascript_parameters": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "description": "Param"
          },
          "description": "CrmParameter names or {type,value}"
        },
        "font_icon": {
          "type": "string"
        },
        "icon_webresource": {
          "type": "string"
        },
        "tooltip_title": {
          "type": "string"
        },
        "tooltip_description": {
          "type": "string"
        },
        "sequence": {
          "type": "integer"
        },
        "hidden": {
          "type": "boolean"
        },
        "app_name": {
          "type": "string",
          "description": "display/unique name"
        },
        "origin": {
          "type": "string",
          "enum": [
            "default",
            "migrated",
            "enhanced_migrated",
            "all"
          ]
        },
        "action_type": {
          "type": "string",
          "enum": [
            "none",
            "formula",
            "javascript"
          ]
        },
        "name_filter": {
          "type": "string"
        },
        "include_rules": {
          "type": "boolean",
          "default": false
        },
        "include_children": {
          "type": "boolean",
          "default": false
        },
        "max_records": {
          "type": "integer",
          "default": 50
        },
        "items": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "label": {
                "type": "string"
              },
              "onclick_type": {
                "type": "string",
                "enum": [
                  "none",
                  "javascript",
                  "formula"
                ]
              },
              "javascript_webresource": {
                "type": "string"
              },
              "javascript_function": {
                "type": "string"
              },
              "javascript_parameters": {
                "type": [
                  "array",
                  "string"
                ],
                "items": {
                  "description": "Param"
                },
                "description": "CrmParameter names or {type,value}"
              },
              "sequence": {
                "type": [
                  "string",
                  "integer"
                ],
                "description": "Sequence"
              }
            },
            "additionalProperties": true
          },
          "description": "flyout/split items"
        },
        "flyout_command_id": {
          "type": "string",
          "description": "command parent GUID"
        },
        "scope": {
          "type": "string",
          "description": "command",
          "enum": [
            "app",
            "table",
            "global"
          ]
        },
        "uniquename": {
          "type": "string",
          "description": "command"
        },
        "formula_component_library_id": {
          "type": "string",
          "description": "command onclick_type='formula': same-app Component Library canvasapp GUID"
        },
        "formula_component_name": {
          "type": "string",
          "description": "command onclick_type='formula': Component Library component identifier (not raw Power Fx)"
        },
        "formula_function_name": {
          "type": "string",
          "description": "command onclick_type='formula': Component Library function identifier (not raw Power Fx)"
        },
        "powerfx_formula": {
          "type": "string",
          "description": "command: rejected if raw Power Fx text is passed (author formula body in Command Designer)"
        },
        "visibility_type": {
          "type": "string",
          "description": "command visibility",
          "enum": [
            "none",
            "formula",
            "classic"
          ]
        },
        "visibility_component_library_id": {
          "type": "string",
          "description": "command visibility_type='formula': same-app Component Library canvasapp GUID"
        },
        "visibility_component_name": {
          "type": "string",
          "description": "command visibility_type='formula': Component Library component identifier"
        },
        "visibility_function_name": {
          "type": "string",
          "description": "command visibility_type='formula': Component Library function identifier"
        },
        "visibility_formula": {
          "type": "string",
          "description": "command: rejected if raw Power Fx text is passed"
        },
        "rule_id": {
          "type": "string",
          "description": "command update_rule/delete_rule: appactionrule GUID"
        },
        "rule_name": {
          "type": "string",
          "description": "command create_rule/update_rule: classic rule name"
        },
        "rule_type": {
          "type": "string",
          "description": "command create_rule/update_rule",
          "enum": [
            "enable",
            "display"
          ]
        },
        "rule_definition": {
          "type": "string",
          "description": "command create_rule/update_rule: classic XML/JSON rule definition (not raw Power Fx)"
        },
        "parent_appaction_id": {
          "type": "string",
          "description": "command group/child: parent container appaction GUID"
        },
        "button_sequence_priority": {
          "type": "integer",
          "description": "command group/child: ButtonSequencePriority ordering"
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

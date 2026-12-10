## Summary

| Field | Value |
|---|---|
| Tool name | `manage_logic` |
| MCP title | `Manage Dataverse Custom APIs, Power Fx functions, and automation lifecycle` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageLogicTool.cs` |
| Estimated token count | `~1508 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage Custom API definitions, Dataverse Power Fx functions, and automation activation.

RESOURCES & ACTIONS:
- 'custom_api': list | detail | create | update | delete | undo
- 'function': list | detail | validate | invoke (create/update/delete gated)

- 'flow' | 'workflow' | 'business_rule': activate | deactivate | delete | undo (Draft-state recreate from backup)
- 'bpf': activate | deactivate | delete (JSON backup only; undo not supported due to backing-entity lifecycle)

Optional read_instruction (name | sections):
- docs://server_logic_guide | sections: custom_api, function; activate/deactivate=set_state
For read-only inspection of plugins, workflows, flows, BPFs, business rules, or SDK messages, use inspect_automation.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'custom_api', 'function', 'flow', 'workflow', 'business_rule', or 'bpf'. |
| `action` | `string` | No | - | Action: custom_api='list'\|'detail'\|'create'\|'update'\|'delete'\|'undo'; function='list'\|'detail'\|'validate'\|'invoke'; flow/workflow/business_rule='activate'\|'deactivate'\|'delete'\|'undo'; bpf='activate'\|'deactivate'\|'delete'. |
| `name` | `string, null` | No | `null` | Target name: api_name or function_name (Display Name, unique name, or GUID). |
| `entity_name` | `string, null` | No | `null` | custom_api only: bound entity Display or logical name. |
| `solution_name` | `string, null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Resource-specific JSON object. For custom_api, supply request_parameters and response_properties as arrays of objects. For function, supply definition_json and arguments_json as objects. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |
| `id` | `string, null` | No | `null` | Automation only: workflowid (definition GUID) for flow, workflow, business_rule, or bpf. Omit name, entity_name, and solution_name. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'custom_api', 'function', 'flow', 'workflow', 'business_rule', or 'bpf'.",
      "type": "string",
      "enum": [
        "custom_api",
        "function",
        "flow",
        "workflow",
        "business_rule",
        "bpf"
      ]
    },
    "action": {
      "description": "Action: custom_api='list'|'detail'|'create'|'update'|'delete'|'undo'; function='list'|'detail'|'validate'|'invoke'; flow/workflow/business_rule='activate'|'deactivate'|'delete'|'undo'; bpf='activate'|'deactivate'|'delete'.",
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "delete",
        "undo",
        "validate",
        "invoke",
        "activate",
        "deactivate"
      ]
    },
    "name": {
      "description": "Target name: api_name or function_name (Display Name, unique name, or GUID).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "custom_api only: bound entity Display or logical name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Resource-specific JSON object. For custom_api, supply request_parameters and response_properties as arrays of objects. For function, supply definition_json and arguments_json as objects.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "display_name": {
          "type": "string",
          "description": "custom_api. Display label."
        },
        "description": {
          "type": "string",
          "description": "custom_api. Description."
        },
        "binding_type": {
          "type": "string",
          "description": "custom_api. Binding type."
        },
        "is_function": {
          "type": "boolean",
          "description": "custom_api. Expose the API as a function."
        },
        "is_private": {
          "type": "boolean",
          "description": "custom_api. Mark the API private."
        },
        "allowed_custom_processing_step_type": {
          "type": "string",
          "description": "custom_api. Allowed custom processing step type."
        },
        "workflow_sdk_step_enabled": {
          "type": "boolean",
          "description": "custom_api. Allow use as a workflow SDK step."
        },
        "execute_privilege_name": {
          "type": "string",
          "description": "custom_api. Privilege required for execution."
        },
        "request_parameters": {
          "type": "array",
          "description": "custom_api. Request parameter definitions.",
          "items": {
            "type": "object",
            "description": "Custom API parameter or property.",
            "properties": {
              "name": {
                "type": "string",
                "description": "Unique name."
              },
              "display_name": {
                "type": "string",
                "description": "Display label."
              },
              "type": {
                "type": [
                  "string",
                  "integer"
                ],
                "description": "Dataverse type name or code."
              },
              "logical_entity_name": {
                "type": "string",
                "description": "Logical name for an entity reference or entity value."
              },
              "is_optional": {
                "type": "boolean",
                "description": "Whether a request parameter is optional."
              },
              "description": {
                "type": "string",
                "description": "Description."
              },
              "action": {
                "type": "string",
                "description": "Change to make to an existing item."
              }
            },
            "additionalProperties": true
          }
        },
        "response_properties": {
          "type": "array",
          "description": "custom_api. Response property definitions.",
          "items": {
            "type": "object",
            "description": "Custom API parameter or property.",
            "properties": {
              "name": {
                "type": "string",
                "description": "Unique name."
              },
              "display_name": {
                "type": "string",
                "description": "Display label."
              },
              "type": {
                "type": [
                  "string",
                  "integer"
                ],
                "description": "Dataverse type name or code."
              },
              "logical_entity_name": {
                "type": "string",
                "description": "Logical name for an entity reference or entity value."
              },
              "is_optional": {
                "type": "boolean",
                "description": "Whether a request parameter is optional."
              },
              "description": {
                "type": "string",
                "description": "Description."
              },
              "action": {
                "type": "string",
                "description": "Change to make to an existing item."
              }
            },
            "additionalProperties": true
          }
        },
        "include_microsoft": {
          "type": "boolean",
          "description": "custom_api list. Include Microsoft APIs.",
          "default": false
        },
        "status": {
          "type": "string",
          "description": "custom_api list. Filter by status.",
          "default": "active"
        },
        "definition_json": {
          "type": "object",
          "description": "function validate. DevKit function definition.",
          "properties": {
            "displayName": {
              "type": "string",
              "description": "Function display name."
            },
            "formula": {
              "type": "string",
              "description": "Power Fx record expression."
            },
            "description": {
              "type": "string",
              "description": "Function description."
            },
            "inputs": {
              "type": "array",
              "description": "Declared inputs.",
              "items": {
                "type": "object",
                "description": "Function parameter.",
                "properties": {
                  "name": {
                    "type": "string",
                    "description": "Parameter name."
                  },
                  "type": {
                    "type": "string",
                    "description": "Declared Power Fx parameter type."
                  },
                  "description": {
                    "type": "string",
                    "description": "Description."
                  }
                },
                "additionalProperties": true
              }
            },
            "outputs": {
              "type": "array",
              "description": "Declared outputs.",
              "items": {
                "type": "object",
                "description": "Function parameter.",
                "properties": {
                  "name": {
                    "type": "string",
                    "description": "Parameter name."
                  },
                  "type": {
                    "type": "string",
                    "description": "Declared Power Fx parameter type."
                  },
                  "description": {
                    "type": "string",
                    "description": "Description."
                  }
                },
                "additionalProperties": true
              }
            },
            "tableReferences": {
              "type": "array",
              "description": "Referenced table logical names.",
              "items": {
                "type": "string"
              }
            }
          },
          "additionalProperties": true
        },
        "arguments_json": {
          "type": "object",
          "description": "function invoke. Map declared input names to argument values.",
          "properties": {
            "inputName": {
              "description": "Example key. Use the real input name and type from function detail."
            }
          },
          "additionalProperties": true
        },
        "record_id": {
          "type": "string",
          "description": "function invoke. Bound record GUID for an entity-bound function."
        },
        "max_records": {
          "type": "integer",
          "description": "custom_api or function list. Limit results. Defaults to 100 and 50, respectively."
        },
        "include_managed": {
          "type": "boolean",
          "description": "function list. Include managed functions.",
          "default": false
        },
        "backup_path": {
          "type": "string",
          "description": "custom_api, flow, workflow, or business_rule undo. Path to the Envelope v2 backup file."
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
    },
    "id": {
      "description": "Automation only: workflowid (definition GUID) for flow, workflow, business_rule, or bpf. Omit name, entity_name, and solution_name.",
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

- List, inspect, create, update, delete, or undo Dataverse Custom API definitions along with their request parameters and response properties (`resource: "custom_api"`).
- List, inspect, validate, or invoke Dataverse Power Fx functions (`resource: "function"`).
- Activate, deactivate, delete, or undo (Draft-state recreate from backup) cloud flows (`flow`), classic workflows (`workflow`), and business rules (`business_rule`), or activate/deactivate/delete Business Process Flows (`bpf`).

## Notes

- For read-only inspection of plug-ins, workflows, flows, BPFs, business rules, SLAs, duplicate rules, or SDK messages, use `inspect_automation`.
- `function` supports `list`, `detail`, `validate`, and `invoke`; `create`/`update`/`delete` are gated.
- Automation actions (`flow`, `workflow`, `business_rule`, `bpf`) select the process definition solely by its GUID in `id` (omit `name`, `entity_name`, `solution_name`). Deleting saves an Envelope v2 backup after MCP Elicitation confirmation; `flow`, `workflow`, and `business_rule` support `action: "undo"` (recreated in Draft state), whereas `bpf` saves a JSON backup only (`undo` is not supported due to backing-entity lifecycle).
- `custom_api` `delete` also saves an Envelope v2 backup and supports `action: "undo"` with `payload.backup_path`.
- Optional instruction guide via `read_instruction`: `docs://server_logic_guide` (sections: `custom_api`, `function`, `set_state`).
- Replaces the former standalone tools `manage_custom_api` and `manage_function` (and adds automation lifecycle actions for `flow`, `workflow`, `business_rule`, and `bpf`).

## Example

```json
{
  "resource": "custom_api",
  "action": "list",
  "solution_name": "ContosoCore",
  "payload": {
    "status": "active",
    "max_records": 50
  }
}
```

## Output

Returns a structured JSON object with Custom API definitions and parameter/property schemas, Power Fx function validation/invocation results, or automation activation/deactivation/delete/undo summaries (including backup file paths when applicable).

## Prompt Examples

- "Use `manage_logic` to create an unbound Custom API `contoso_CalculateDiscount` in solution `ContosoCore` with input and output parameters."
- "Validate a Power Fx function definition and invoke an existing Dataverse function with `manage_logic` (`resource='function'`)."
- "Deactivate the classic workflow with GUID `00000000-0000-0000-0000-000000000001` using `manage_logic` (`resource='workflow'`)."

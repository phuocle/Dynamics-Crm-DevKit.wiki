## Summary

| Field | Value |
|---|---|
| Tool name | `manage_logic` |
| MCP title | `Manage Dataverse Custom APIs, Power Fx functions, and automation lifecycle` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageLogicTool.cs` |
| Estimated token count | `~2278 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Manage Custom API definitions, Classic Custom Actions, Dataverse Power Fx functions, duplicate detection rules, and automation lifecycle.
- 'custom_api': list | detail | create | update | delete | undo | invoke
- 'classic_action': list | detail | validate | create | update | activate | deactivate | delete (category=3; XAML authoring blocked with Designer/Solution guidance)
- 'function': list | detail | validate | invoke | list_automated | capabilities (create/update/delete & automated authoring gated; invoke supports scalars + Entity/EntityReference/Money/Picklist)
- 'business_rule': validate | create | update | activate | deactivate | delete | undo (flat IF/ELSE IF/ELSE only; blocks nested IF, BPF stage, and related-entity conditions)
- 'workflow': validate | create | update | execute_workflow | activate | deactivate | delete | undo (Draft-only authoring from template/exported XAML; Active on-demand execute_workflow)
- 'flow': validate_definition | create_definition | update_definition | run | resubmit | cancel | activate | deactivate | delete | undo (Draft-state authoring; run/resubmit/cancel require Power Automate Management external channel)
- 'bpf': validate | activate | deactivate | delete (read-only graph validation; direct stage mutation & undo blocked due to backing-entity lifecycle)
- 'duplicate_rule': list | detail | create | update | publish | unpublish | delete (requires unpublish before update/delete)
Optional read_instruction (name | sections):
- docs://server_logic_guide | sections: custom_api, classic_action, function; business_rule_authoring, workflow_authoring, duplicate_rule; activate/deactivate=set_state
Inspection: inspect_automation.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `name` | `string | null` | No | `null` | API/function display/unique name or GUID; optional business_rule name override |
| `entity_name` | `string | null` | No | `null` | custom_api bound or business_rule target table display/logical name |
| `solution_name` | `string | null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | invoke: arguments_json, record_id if bound. function: definition_json. business_rule: definition, activate, expected_version. |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |
| `id` | `string | null` | No | `null` | Automation definition GUID (activate/deactivate/delete and business_rule update). |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "custom_api",
        "classic_action",
        "function",
        "flow",
        "workflow",
        "business_rule",
        "bpf",
        "duplicate_rule"
      ]
    },
    "action": {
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
        "list_automated",
        "capabilities",
        "activate",
        "deactivate",
        "execute_workflow",
        "publish",
        "unpublish",
        "validate_definition",
        "create_definition",
        "update_definition",
        "run",
        "resubmit",
        "cancel"
      ]
    },
    "name": {
      "description": "API/function display/unique name or GUID; optional business_rule name override",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "custom_api bound or business_rule target table display/logical name",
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
      "description": "invoke: arguments_json, record_id if bound. function: definition_json. business_rule: definition, activate, expected_version.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "unique_name": {
          "type": "string",
          "description": "classic_action: unique name"
        },
        "display_name": {
          "type": "string",
          "description": "custom_api/classic_action"
        },
        "description": {
          "type": "string",
          "description": "custom_api/classic_action/workflow/duplicate_rule"
        },
        "binding_type": {
          "type": "string",
          "description": "custom_api",
          "enum": [
            "Global",
            "Entity",
            "EntityCollection"
          ]
        },
        "binding": {
          "type": "string",
          "description": "classic_action",
          "enum": [
            "global",
            "bound"
          ]
        },
        "is_function": {
          "type": "boolean",
          "description": "custom_api"
        },
        "is_private": {
          "type": "boolean",
          "description": "custom_api"
        },
        "allowed_custom_processing_step_type": {
          "type": "string",
          "description": "custom_api",
          "enum": [
            "None",
            "AsyncOnly",
            "SyncAndAsync"
          ]
        },
        "workflow_sdk_step_enabled": {
          "type": "boolean",
          "description": "custom_api"
        },
        "execute_privilege_name": {
          "type": "string",
          "description": "custom_api"
        },
        "request_parameters": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "display_name": {
                "type": "string"
              },
              "type": {
                "type": [
                  "string",
                  "integer"
                ],
                "description": "Name/code"
              },
              "logical_entity_name": {
                "type": "string"
              },
              "is_optional": {
                "type": "boolean"
              },
              "description": {
                "type": "string"
              },
              "action": {
                "type": "string",
                "enum": [
                  "add",
                  "update",
                  "remove"
                ]
              }
            },
            "additionalProperties": true
          },
          "description": "custom_api"
        },
        "response_properties": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "display_name": {
                "type": "string"
              },
              "type": {
                "type": [
                  "string",
                  "integer"
                ],
                "description": "Name/code"
              },
              "logical_entity_name": {
                "type": "string"
              },
              "description": {
                "type": "string"
              },
              "action": {
                "type": "string",
                "enum": [
                  "add",
                  "update",
                  "remove"
                ]
              }
            },
            "additionalProperties": true
          },
          "description": "custom_api"
        },
        "input_parameters": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "type": {
                "type": "string"
              }
            },
            "additionalProperties": true
          },
          "description": "classic_action validate: input parameter descriptors"
        },
        "output_parameters": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "type": {
                "type": "string"
              }
            },
            "additionalProperties": true
          },
          "description": "classic_action validate: output parameter descriptors"
        },
        "include_microsoft": {
          "type": "boolean",
          "description": "custom_api list: managed including 3rd-party",
          "default": false
        },
        "status": {
          "type": "string",
          "description": "custom_api/classic_action/duplicate_rule list",
          "default": "active",
          "enum": [
            "active",
            "inactive",
            "draft",
            "suspended",
            "published",
            "unpublished",
            "all"
          ]
        },
        "definition_json": {
          "type": "object",
          "properties": {
            "displayName": {
              "type": "string"
            },
            "formula": {
              "type": "string",
              "description": "Power Fx {..}"
            },
            "description": {
              "type": "string"
            },
            "inputs": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "type": {
                    "type": "string",
                    "enum": [
                      "boolean",
                      "datetime",
                      "decimal",
                      "float",
                      "integer",
                      "string"
                    ]
                  },
                  "description": {
                    "type": "string"
                  }
                },
                "additionalProperties": true
              },
              "description": "Inputs"
            },
            "outputs": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "type": {
                    "type": "string",
                    "enum": [
                      "boolean",
                      "datetime",
                      "decimal",
                      "float",
                      "integer",
                      "string"
                    ]
                  },
                  "description": {
                    "type": "string"
                  }
                },
                "additionalProperties": true
              },
              "description": "Outputs"
            },
            "tableReferences": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "additionalProperties": true,
          "description": "function/business_rule/classic_action JSON"
        },
        "definition": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "name": {
              "type": "string"
            },
            "description": {
              "type": "string"
            },
            "scope": {
              "type": "string",
              "default": "entity",
              "enum": [
                "entity",
                "all_forms",
                "form"
              ]
            },
            "form": {
              "type": "string",
              "description": "scope='form' name/GUID"
            },
            "branches": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "is_else": {
                    "type": "boolean",
                    "default": false
                  },
                  "logic": {
                    "type": "string",
                    "default": "and",
                    "enum": [
                      "and",
                      "or"
                    ]
                  }
                },
                "additionalProperties": true
              }
            }
          },
          "additionalProperties": true,
          "description": "business_rule JSON ({name,scope,form?,branches:[{conditions,actions}]}); see business_rule_authoring"
        },
        "activate": {
          "type": "boolean",
          "description": "business_rule"
        },
        "expected_version": {
          "type": "string",
          "description": "business_rule/workflow versionnumber guard"
        },
        "xaml": {
          "type": "string",
          "description": "workflow validate/create/update: exported Workflow Foundation XAML (never freeform/DSL)"
        },
        "template_id": {
          "type": "string",
          "description": "workflow create: workflow template GUID (type=3, category=0)"
        },
        "mode": {
          "type": "string",
          "description": "workflow create",
          "enum": [
            "background",
            "realtime"
          ]
        },
        "scope": {
          "type": "string",
          "description": "workflow create",
          "enum": [
            "user",
            "business_unit",
            "parent_child_bu",
            "organization"
          ]
        },
        "ondemand": {
          "type": "boolean",
          "description": "workflow create/update: allow on-demand execution"
        },
        "matching_entity_name": {
          "type": "string",
          "description": "duplicate_rule: matching table logical name (defaults to entity_name)"
        },
        "exclude_inactive_records": {
          "type": "boolean",
          "description": "duplicate_rule: exclude inactive records",
          "default": true
        },
        "is_case_sensitive": {
          "type": "boolean",
          "description": "duplicate_rule: case-sensitive matching",
          "default": false
        },
        "conditions": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "base_attribute": {
                "type": "string",
                "description": "Base table attribute logical name"
              },
              "matching_attribute": {
                "type": "string",
                "description": "Matching table attribute logical name"
              },
              "operator": {
                "type": "string",
                "description": "exact_match|same_first_characters|same_last_characters|same_date|same_date_and_time|exact_match_picklist_label|exact_match_picklist_value"
              },
              "operator_param": {
                "type": "integer",
                "description": "Character count 1-450 for first/last characters",
                "minimum": 1
              },
              "ignore_blank_values": {
                "type": "boolean",
                "default": false
              }
            },
            "additionalProperties": true
          },
          "description": "duplicate_rule create/update: duplicaterulecondition entries"
        },
        "wait_for_completion": {
          "type": "boolean",
          "description": "duplicate_rule publish: poll publish job status",
          "default": true
        },
        "arguments_json": {
          "type": "object",
          "properties": {
            "inputName": {
              "description": "Input value"
            }
          },
          "additionalProperties": true,
          "description": "invoke inputs"
        },
        "record_id": {
          "type": "string",
          "description": "invoke or workflow execute_workflow target record GUID"
        },
        "redact_fields": {
          "description": "custom_api invoke: bool or output names"
        },
        "max_records": {
          "type": "integer",
          "description": "custom_api/classic_action/function/duplicate_rule"
        },
        "include_managed": {
          "type": "boolean",
          "description": "function/classic_action list",
          "default": false
        },
        "backup_path": {
          "type": "string",
          "description": "undo v2 file"
        },
        "clientdata": {
          "type": "string",
          "description": "flow validate_definition/create_definition/update_definition: Cloud Flow clientdata JSON"
        },
        "check_connection_references": {
          "type": "boolean",
          "description": "flow authoring: verify connectionreference records in Dataverse",
          "default": true
        },
        "run_id": {
          "type": "string",
          "description": "flow resubmit/cancel: Power Automate run ID"
        },
        "trigger_name": {
          "type": "string",
          "description": "flow run: trigger name"
        },
        "inputs_json": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "name": {
              "description": "Field"
            },
            "description": {
              "description": "Field"
            }
          },
          "additionalProperties": true,
          "description": "flow run: trigger inputs"
        },
        "idempotency_key": {
          "type": "string",
          "description": "flow resubmit: duplicate-resubmit guard key"
        },
        "environment_id": {
          "type": "string",
          "description": "flow run/resubmit/cancel: Power Platform environment ID"
        },
        "check_active_instances": {
          "type": "boolean",
          "description": "bpf validate: warn about active BPF instances",
          "default": true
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
    },
    "id": {
      "description": "Automation definition GUID (activate/deactivate/delete and business_rule update).",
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

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_logic` |
| MCP title | Manage Dataverse Custom APIs, Power Fx functions, and automation state |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageLogicTool.cs` |
| Estimated token count | ~1689 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Manage Custom API definitions, Dataverse Power Fx functions, and automation activation.

RESOURCES & ACTIONS:
- 'custom_api': list | detail | create | update | delete
- 'function': list | detail | validate | invoke (create/update/delete gated)

- 'flow' | 'workflow' | 'business_rule' | 'bpf': activate | deactivate by definition GUID in id

Read docs://server_logic_guide for payload contracts. For read-only inspection of plugins, workflows, flows, BPFs, business rules, or SDK messages, use inspect_automation.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'custom_api', 'function', 'flow', 'workflow', 'business_rule', or 'bpf'. |
| `action` | `string` | No | - | Action: custom_api='list'\|'detail'\|'create'\|'update'\|'delete'; function='list'\|'detail'\|'validate'\|'invoke'; automation='activate'\|'deactivate'. |
| `name` | `string \| null` | No | `null` | Target name: api_name or function_name (Display Name, unique name, or GUID). |
| `entity_name` | `string \| null` | No | `null` | custom_api only: bound entity Display or logical name. |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Resource-specific JSON object. For custom_api, supply request_parameters and response_properties as arrays of objects. For function, supply definition_json and arguments_json as objects. See docs://server_logic_guide. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |
| `id` | `string \| null` | No | `null` | Automation only: workflowid (definition GUID) for flow, workflow, business_rule, or bpf. Omit name, entity_name, and solution_name. |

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
      "description": "Action: custom_api='list'|'detail'|'create'|'update'|'delete'; function='list'|'detail'|'validate'|'invoke'; automation='activate'|'deactivate'.",
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "delete",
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
      "description": "Resource-specific JSON object. For custom_api, supply request_parameters and response_properties as arrays of objects. For function, supply definition_json and arguments_json as objects. See docs://server_logic_guide.",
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

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | Referenced by tool metadata. Custom API mutation payload examples, filtering patterns, list/detail modes, and entity scoping for server-logic tools. |

## When To Use

Manage Custom API definitions, work with Power Fx functions, and activate or deactivate existing automation.

## Notes

- Use inspect_automation to inspect automation definitions. For activation, pass the definition GUID in id.
- Function create/update/delete are gated. Deleting a Custom API or removing its parameters or response properties follows the Elicitation policy.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.

## Example

```json
{
  "resource": "custom_api",
  "action": "list"
}
```

```json
{
  "resource": "function",
  "action": "list"
}
```

## Output

Returns Custom API or function metadata, validation or invocation output, or automation state and the mutation outcome.

## Prompt Examples

- "List our custom APIs and inspect the request contract of the selected API."
- "List Power Fx functions in this environment."
- "Inspect the state of this cloud flow before an activation request."

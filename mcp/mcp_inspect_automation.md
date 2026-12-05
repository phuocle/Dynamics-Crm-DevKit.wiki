## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_automation` |
| MCP title | Inspect plugins, workflows, cloud flows, BPFs, business rules, and SDK messages |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectAutomationTool.cs` |
| Estimated token count | ~1282 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

## MCP Tool Description (Exact)

```text
Inspect Dataverse server-side logic and automation definitions.

RESOURCES:
- 'plugins': assemblies, types, steps, images, or download DLL/.nupkg (options.download=true)
- 'workflows': classic background/realtime workflows (id set = detail with decompiled XAML)
- 'flows': Power Automate cloud flows, definition (options.include_definition=true with id), and run history (options.action='runs' with id)
- 'bpfs': Business Process Flows and stages
- 'business_rules': client-side business rules for entity_name (decompiled DSL steps in detail)
- 'slas': Service Level Agreements & SLA items (id set = detail)
- 'duplicate_rules': Duplicate Detection Rules & conditions (id set = detail)
- 'messages': SDK messages and legacy workflow Custom Actions (MIGRATION RULE: inspect/convert ONE custom action at a time in detail mode)

Optional read_instruction (name | sections):
- docs://server_logic_guide | sections: tool_overview, list_vs_detail, plugins, workflows, flows, bpfs, business_rules, messages
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'plugins', 'workflows', 'flows', 'bpfs', 'business_rules', 'slas', 'duplicate_rules', or 'messages'. |
| `entity_name` | `string \| null` | No | `null` | Entity Display/logical name filter (required for business_rules; 'none'/empty = global for messages). |
| `id` | `string \| null` | No | `null` | GUID for detail mode (workflow_id, flow_id, bpf_id, rule_id; or assembly_id for plugins download). |
| `name` | `string \| null` | No | `null` | Name filter/selector (plugins: assembly_name; workflows/flows: name_filter; bpfs: bpf_name; messages: message_name → detail). |
| `status` | `string \| null` | No | `null` | State filter. Defaults: workflows='active', flows='active', bpfs='all', business_rules='' (all). |
| `max_records` | `integer \| null` | No | `null` | List cap. Defaults: plugins/messages=100, others=50. |
| `options` | `object` | No | - | Resource-specific options. plugins: {message_name, type_name, stage, mode, active_only, include_images, include_config, download, assembly_id, package_id, package_name}. workflows: {mode, trigger_field}. flows: {action ('list'\|'runs'), owner_filter, status_filter, minutes_ago, include_definition (Boolean, detail by id only, default false)}. bpfs: {include_stages}. messages: {include_custom_actions}. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'plugins', 'workflows', 'flows', 'bpfs', 'business_rules', 'slas', 'duplicate_rules', or 'messages'.",
      "type": "string",
      "enum": [
        "plugins",
        "workflows",
        "flows",
        "bpfs",
        "business_rules",
        "slas",
        "duplicate_rules",
        "messages"
      ]
    },
    "entity_name": {
      "description": "Entity Display/logical name filter (required for business_rules; 'none'/empty = global for messages).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "GUID for detail mode (workflow_id, flow_id, bpf_id, rule_id; or assembly_id for plugins download).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Name filter/selector (plugins: assembly_name; workflows/flows: name_filter; bpfs: bpf_name; messages: message_name → detail).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "status": {
      "description": "State filter. Defaults: workflows='active', flows='active', bpfs='all', business_rules='' (all).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "max_records": {
      "description": "List cap. Defaults: plugins/messages=100, others=50.",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "options": {
      "description": "Resource-specific options. plugins: {message_name, type_name, stage, mode, active_only, include_images, include_config, download, assembly_id, package_id, package_name}. workflows: {mode, trigger_field}. flows: {action ('list'|'runs'), owner_filter, status_filter, minutes_ago, include_definition (Boolean, detail by id only, default false)}. bpfs: {include_stages}. messages: {include_custom_actions}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "message_name": {
          "type": "string",
          "description": "plugins. Filter steps by SDK message name."
        },
        "type_name": {
          "type": "string",
          "description": "plugins. Filter by plug-in class name."
        },
        "stage": {
          "type": [
            "string",
            "integer"
          ],
          "description": "plugins. Filter by pipeline stage name or numeric code."
        },
        "mode": {
          "type": "string",
          "description": "plugins or workflows. Select the resource's inspection mode."
        },
        "active_only": {
          "type": "boolean",
          "description": "plugins. Include only active steps.",
          "default": true
        },
        "include_images": {
          "type": "boolean",
          "description": "plugins. Include step images.",
          "default": true
        },
        "include_config": {
          "type": "boolean",
          "description": "plugins. Include step configuration.",
          "default": false
        },
        "download": {
          "type": "boolean",
          "description": "plugins. Download an assembly or package.",
          "default": false
        },
        "assembly_id": {
          "type": "string",
          "description": "plugins. Legacy assembly GUID selector. Prefer top-level id for assembly downloads."
        },
        "package_id": {
          "type": "string",
          "description": "plugins. Package GUID."
        },
        "package_name": {
          "type": "string",
          "description": "plugins. Package name."
        },
        "trigger_field": {
          "type": "string",
          "description": "workflows. Filter by the triggering column logical name."
        },
        "action": {
          "type": "string",
          "enum": [
            "list",
            "runs"
          ],
          "default": "list",
          "description": "flows. List flows or inspect runs by flow GUID."
        },
        "owner_filter": {
          "type": "string",
          "description": "flows. Filter by owner."
        },
        "status_filter": {
          "type": "string",
          "description": "flows. Filter runs by status."
        },
        "minutes_ago": {
          "type": "integer",
          "description": "flows. Run lookback in minutes.",
          "default": 1440
        },
        "include_definition": {
          "type": "boolean",
          "description": "flows. Include the full definition for detail by GUID.",
          "default": false
        },
        "include_stages": {
          "type": "boolean",
          "description": "bpfs. Include process stage details.",
          "default": false
        },
        "include_custom_actions": {
          "type": "boolean",
          "description": "messages. Include custom actions and APIs.",
          "default": true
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

This tool does not require any MCP resources.

## When To Use

Inspect registered server logic and automation definitions.

## Notes

- Choose the automation resource and use id for supported detail operations. Cloud flow definitions use options.include_definition and run history uses options.action set to runs.
- Use manage_logic to activate or deactivate an existing flow, workflow, business rule or BPF. Plugin deployment uses devkit server.
- Instruction guide sections are indexed at the end of the tool description and read with `read_instruction`; both `name` and `section` are required, and the `docs://` guides are not MCP resources.

## Example

```json
{
  "resource": "plugins",
  "entity_name": "account",
  "options": {
    "message_name": "Update",
    "include_images": true
  }
}
```

```json
{
  "resource": "flows",
  "id": "11111111-1111-1111-1111-111111111111",
  "options": {
    "include_definition": true
  }
}
```

## Output

Returns resource-specific lists or details. Depending on the resource, details can include plugin steps and images, cloud flow definitions or runs, workflow logic, BPF stages or rule conditions.

## Prompt Examples

- "List Account Update plugin steps with their images."
- "Summarize the definition of this cloud flow."
- "List duplicate detection rules and inspect the conditions of the selected rule."

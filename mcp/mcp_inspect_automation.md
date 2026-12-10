## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_automation` |
| MCP title | `Inspect plugins, workflows, cloud flows, BPFs, business rules, SLAs, duplicate rules, and SDK messages` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectAutomationTool.cs` |
| Estimated token count | `~1162 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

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
| `entity_name` | `string, null` | No | `null` | Entity Display/logical name filter (required for business_rules; 'none'/empty = global for messages). |
| `id` | `string, null` | No | `null` | GUID for detail mode (workflow_id, flow_id, bpf_id, rule_id; or assembly_id for plugins download). |
| `name` | `string, null` | No | `null` | Name filter/selector (plugins: assembly_name; workflows/flows: name_filter; bpfs: bpf_name; messages: message_name → detail). |
| `status` | `string, null` | No | `null` | State filter. Defaults: workflows='active', flows='active', bpfs='all', business_rules='' (all). |
| `max_records` | `integer, null` | No | `null` | List cap. Defaults: plugins/messages=100, others=50. |
| `options` | `object` | No | - | Resource-specific options. plugins: {message_name, type_name, stage, mode, active_only, include_images, include_config, download, assembly_id, package_id, package_name}. workflows: {mode, trigger_field}. flows: {action ('list'\|'runs'), owner_filter, status_filter, minutes_ago, include_definition (Boolean, detail by id only, default false)}. bpfs: {include_stages}. messages: {include_custom_actions}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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

```text
This tool does not require any MCP resources.
```

## When To Use

- Inspect registered plug-in assemblies, packages, types, SDK message processing steps, and step images — or download an assembly DLL / `.nupkg` with `options.download: true`.
- List or inspect classic background/real-time workflows (`workflows`), Power Automate cloud flows and their definitions/run history (`flows`), Business Process Flows and stages (`bpfs`), and client-side Business Rules (`business_rules`).
- Inspect Service Level Agreements (`slas`), Duplicate Detection Rules (`duplicate_rules`), and SDK messages or legacy workflow Custom Actions (`messages`).

## Notes

- Read-only and idempotent; does not modify automation state (use `manage_logic` to activate, deactivate, delete, or undo supported automations).
- Detail mode is triggered by passing `id` (workflow/flow/BPF/rule/SLA/duplicate rule GUID) or `name` (for `messages`). For `flows`, pass `options.include_definition: true` with `id` to include the full flow definition, or `options.action: "runs"` with `id` to inspect run history.
- For `business_rules`, `entity_name` is required. For `messages`, omit `entity_name` (or pass `'none'`) to inspect global/unbound messages; follow the migration rule to inspect/convert one legacy Custom Action at a time.
- Optional instruction guide via `read_instruction`: `docs://server_logic_guide` (sections: `tool_overview`, `list_vs_detail`, `plugins`, `workflows`, `flows`, `bpfs`, `business_rules`, `messages`).
- Replaces the former standalone tools `get_plugins`, `get_workflows`, `get_flows`, `get_business_process_flows`, `get_business_rules`, and `get_messages` (and adds `slas` and `duplicate_rules`).

## Example

```json
{
  "resource": "plugins",
  "entity_name": "account",
  "options": {
    "active_only": true,
    "include_images": true
  }
}
```

## Output

Returns a structured JSON object tailored to the selected `resource` (counts plus lists or detailed definitions, decompiled workflow XAML / business rule DSL steps, flow runs, SLA items, duplicate rule conditions, or downloaded assembly file metadata) alongside a concise `[Success]` summary.

## Prompt Examples

- "Use `inspect_automation` to list all active plug-in steps and images registered on the `account` table."
- "Inspect the Power Automate cloud flows in this environment with `inspect_automation` and check recent failed runs for a specific flow."
- "List all active Business Rules and Duplicate Detection Rules on `contact` using `inspect_automation` and summarize their triggers."

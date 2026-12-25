## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_automation` |
| MCP title | `Inspect plugins, workflows, cloud flows, BPFs, business rules, SLAs, duplicate rules, and SDK messages` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectAutomationTool.cs` |
| Estimated token count | `~988 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Inspect Dataverse server logic and automation. Use id for definition detail, message name for SDK detail.
- 'plugins': assemblies, types, steps, images, DLL/.nupkg download
- 'workflows': classic, decompiled XAML
- 'flows': Power Automate. With id: include_definition, options.action='runs', or options.action='action_io' (requires run_id + action_name; respects secureInputs/secureOutputs)
- 'bpfs': Business Process Flows, stages, steps, branches, and security roles
- 'business_rules': client DSL for entity_name
- 'slas': Service Level Agreements and items
- 'duplicate_rules': detection rules and conditions
- 'messages': SDK messages and legacy Custom Actions. Inspect/convert ONE action at a time in detail.
Custom APIs and Power Fx: manage_logic.
Optional read_instruction (name | sections):
- docs://server_logic_guide | sections: tool_overview, list_vs_detail; plugins, workflows, flows; bpfs, business_rules, messages
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `entity_name` | `string | null` | No | `null` | Display/logical name. Required for business_rules. messages: none/empty for global |
| `id` | `string | null` | No | `null` | Detail GUID or assembly GUID to download |
| `name` | `string | null` | No | `null` | Assembly, workflow/flow filter, BPF or message (detail) |
| `status` | `string | null` | No | `null` | Defaults active for workflows/flows, all for bpfs/business_rules |
| `max_records` | `integer | null` | No | `null` | List cap. Defaults: plugins/messages=100, others=50. |
| `options` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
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
      "description": "Display/logical name. Required for business_rules. messages: none/empty for global",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "Detail GUID or assembly GUID to download",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Assembly, workflow/flow filter, BPF or message (detail)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "status": {
      "description": "Defaults active for workflows/flows, all for bpfs/business_rules",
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
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "message_name": {
          "type": "string",
          "description": "plugins: SDK message"
        },
        "type_name": {
          "type": "string",
          "description": "plugins: class"
        },
        "stage": {
          "type": "string",
          "description": "plugins",
          "enum": [
            "prevalidation",
            "preoperation",
            "postoperation",
            "mainoperation"
          ]
        },
        "mode": {
          "type": "string",
          "description": "plugins: 'sync' or 'async'; workflows: 'background' or 'realtime'.",
          "enum": [
            "sync",
            "async",
            "background",
            "realtime"
          ]
        },
        "active_only": {
          "type": "boolean",
          "description": "plugins",
          "default": true
        },
        "include_images": {
          "type": "boolean",
          "description": "plugins",
          "default": true
        },
        "include_config": {
          "type": "boolean",
          "description": "plugins",
          "default": false
        },
        "download": {
          "type": "boolean",
          "description": "plugins: assembly/package",
          "default": false
        },
        "package_id": {
          "type": "string",
          "description": "plugins: GUID"
        },
        "package_name": {
          "type": "string",
          "description": "plugins"
        },
        "trigger_field": {
          "type": "string",
          "description": "workflows: trigger column logical name"
        },
        "action": {
          "type": "string",
          "enum": [
            "list",
            "runs",
            "action_io"
          ],
          "default": "list",
          "description": "flows. List flows, inspect runs by flow GUID, or inspect action_io metadata (respects secureInputs/secureOutputs)."
        },
        "run_id": {
          "type": "string",
          "description": "flows (action='action_io'): flow run GUID"
        },
        "action_name": {
          "type": "string",
          "description": "flows (action='action_io'): action name"
        },
        "owner_filter": {
          "type": "string",
          "description": "flows"
        },
        "status_filter": {
          "type": "string",
          "description": "flows: run status",
          "enum": [
            "succeeded",
            "failed",
            "running",
            "cancelled",
            "waiting",
            "paused",
            "skipped",
            "suspended"
          ]
        },
        "minutes_ago": {
          "type": "integer",
          "description": "flows",
          "default": 1440
        },
        "include_definition": {
          "type": "boolean",
          "description": "flows: detail by GUID",
          "default": false
        },
        "include_stages": {
          "type": "boolean",
          "description": "bpfs: include stages, steps, branches, and security roles",
          "default": false
        },
        "include_details": {
          "type": "boolean",
          "description": "bpfs: alias for include_stages",
          "default": false
        },
        "include_custom_actions": {
          "type": "boolean",
          "description": "messages: include APIs too",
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

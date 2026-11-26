## Summary

| Field | Value |
|---|---|
| Tool name | `get_plugins` |
| MCP title | `List plugin registrations and steps` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetPluginsTool.cs` |
| Estimated token count | `~1205 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Plugin assemblies, types, steps. No filters = assembly list. assembly_name (1 match) = detail (types+steps+images). entity_name = steps on entity (wins over assembly_name). Stages: PreValidation/PreOperation/PostOperation/MainOperation (Custom API/DataProvider). include_config=true only for secure config inspection.

WHEN TO USE:
- Inspect a plugin assembly's types+steps before refactoring/disabling
- Find steps registered on an entity (entity_name wins over assembly_name)
- Check if a field triggers any plugin (trigger_field + entity_name)
- Find synchronous plugins (mode='sync'; Pre-op can cancel/rollback)

For plugin and related server-logic inspection modes, read docs://server_logic_guide.

RELATED TOOLS:
- get_plugin_trace_logs → execution traces
- get_system_jobs → async failures
- get_messages → SDK messages + legacy Custom Actions
- manage_custom_api (action='list' or 'detail') → modern Custom API definitions
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `assembly_name` | `string` | No | `""` | Assembly name contains. 1 match → detail; 0/2+ → disambiguation. Empty = list all. |
| `entity_name` | `string` | No | `""` | Steps for entity Display/logical name. Wins over assembly_name. |
| `message_name` | `string` | No | `""` | SDK message name (Create, Update, …). Empty = all. |
| `type_name` | `string` | No | `""` | Plugin type typename contains. Empty = all. |
| `include_images` | `boolean` | No | `true` | Include pre/post images. Default true. |
| `include_config` | `boolean` | No | `false` | Include unsecure/secure config (security-sensitive). Default false. |
| `stage` | `string` | No | `""` | 'prevalidation'/'preoperation'/'postoperation'/'mainoperation'. Empty = all. |
| `mode` | `string` | No | `""` | 'sync' / 'async'. Empty = both. |
| `active_only` | `boolean` | No | `true` | Only activated steps. Default true. |
| `max_records` | `integer` | No | `100` | 1-500. Default 100. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "assembly_name": {
      "description": "Assembly name contains. 1 match → detail; 0/2+ → disambiguation. Empty = list all.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Steps for entity Display/logical name. Wins over assembly_name.",
      "type": "string",
      "default": ""
    },
    "message_name": {
      "description": "SDK message name (Create, Update, …). Empty = all.",
      "type": "string",
      "default": ""
    },
    "type_name": {
      "description": "Plugin type typename contains. Empty = all.",
      "type": "string",
      "default": ""
    },
    "include_images": {
      "description": "Include pre/post images. Default true.",
      "type": "boolean",
      "default": true
    },
    "include_config": {
      "description": "Include unsecure/secure config (security-sensitive). Default false.",
      "type": "boolean",
      "default": false
    },
    "stage": {
      "description": "'prevalidation'/'preoperation'/'postoperation'/'mainoperation'. Empty = all.",
      "type": "string",
      "default": ""
    },
    "mode": {
      "description": "'sync' / 'async'. Empty = both.",
      "type": "string",
      "default": ""
    },
    "active_only": {
      "description": "Only activated steps. Default true.",
      "type": "boolean",
      "default": true
    },
    "max_records": {
      "description": "1-500. Default 100.",
      "type": "integer",
      "default": 100
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | The tool description says: for plugin and related server-logic inspection modes, read docs://server_logic_guide — it documents the list/detail modes and filter semantics used here. |

## When To Use

- Audit which plugin assemblies are registered on the environment before refactoring or disabling server-side logic.
- Find every step registered on one entity — pass `entity_name` and narrow with `message_name`, `stage`, or `mode`.
- Check whether a field triggers plugin logic by combining `entity_name` with a filter and inspecting each step's `filteringAttributes`.
- Locate synchronous (realtime) steps that can cancel or roll back a transaction with `mode='sync'`.
- Inspect a single assembly's types and steps in one call by passing a unique `assembly_name` fragment.

## Notes

- Three result modes from one tool: no filters returns the assembly list (`mode=assemblies`, plus plugin packages), `entity_name` returns `mode=steps` (entity_name wins over assembly_name), and a single-match `assembly_name` returns `mode=detail` (types + steps). Zero matches errors; two or more matches return a disambiguation list with per-assembly `typeCount` — no auto-detail.
- `stage`, `mode`, `message_name`, and `type_name` filters require `entity_name` or `assembly_name`; supplying them alone returns an error telling you to add one.
- `message_name` is validated against `sdkmessage` up front (hint points to `get_messages`); `stage` accepts only prevalidation/preoperation/postoperation/mainoperation and `mode` only sync/async, with the accepted values echoed in the hint.
- `max_records` is clamped to 1-500 (default 100); hidden assemblies (`ishidden=true`) are always excluded; in entity mode the steps are post-filtered so outer-join leakage from other entities or unbound steps is removed. Pre/post images (`include_images=true`, default) are fetched in batches of 50 step IDs.
- `include_config=true` is the only way unsecure/secure configuration is returned (security-sensitive — keep false for routine inspection). Read-only tool; no dry-run. Validation errors follow the `[Error]`/`[Hint]` convention.

## Example

```json
{
  "entity_name": "account",
  "message_name": "Create",
  "stage": "postoperation",
  "max_records": 50
}
```

## Output

- Success returns structured JSON (`GetPluginsResult`) with `totalCount`, `mode` (`assemblies`/`steps`/`detail`), and the matching `assemblies`/`steps`/`packages` arrays plus a one-line summary prefixed `[Success]` (e.g. `[Success] 1 plugin step on account.`).
- Assembly entries carry `name`, `version`, `isolationMode`, `sourceType`, `isManaged`, `typeCount`, and optional `managedIdentity`; step entries carry `stage` (PreValidation/PreOperation/PostOperation/MainOperation), `mode`, `rank`, `filteringAttributes`, `status`, and `images[]` when `include_images=true`; `unsecureConfig`/`secureConfig` appear only with `include_config=true`.
- Errors return `IsError=true` with `[Error]` text plus a `[Hint]` (e.g. `[Error] Invalid stage 'invalid'.` / `[Hint] Use 'prevalidation', 'preoperation', 'postoperation', or 'mainoperation'.`).

## Prompt Examples

- "Show me how to use `get_plugins` to list every plugin step registered on the account entity."
- "Use `get_plugins` to inspect the types and steps inside the Dev.AllInOne.Server assembly before we refactor it."
- "Check whether any synchronous plugin runs on Create of contact with `get_plugins` and summarize what I should do next."

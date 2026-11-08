## Summary

| Field | Value |
|---|---|
| Tool name | `manage_environment_variable` |
| MCP title | `Manage environment variables` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageEnvironmentVariableTool.cs` |
| Estimated token count | `~804 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse environment variables (definition + current value). Actions: 'list', 'detail' (read-only) | 'create', 'update', 'delete', 'clear' (mutations — confirm first). CREATE uses the publisher prefix from solution_name directly. 'create' REQUIRES solution_name+display_name+type; schema name = publisher prefix of solution_name + display name (blocks reserved prefix 'new'; rejects if display/schema name exists → use update). Type immutable after create — delete+recreate to change. 'update' with empty value leaves the current value untouched — use 'clear' to remove it. 'clear' removes current value only (definition+default remain). 'delete' is irreversible (no backup). Secret-type values are masked as '(secret)' in all outputs.

WHEN TO USE:
- Create or update env vars used by apps, flows, or integrations
- Inspect default/current values; move config between environments via solutions

RELATED TOOLS:
- execute_webapi → environmentvariable* endpoints are blocked; use this tool
- get_solution_components → verify a variable's solution membership
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update', 'delete', 'clear'. |
| `variable_name` | `string` | No | `""` | Display/schema name with prefix (e.g. 'v4_ApiEndpoint'). Required: detail/update/delete/clear. Omit for create (derived from solution). |
| `solution_name` | `string` | No | `""` | Display/unique name or GUID. 'list': filter. 'create': REQUIRED (resolves publisher prefix). |
| `max_records` | `integer` | No | `50` | List only. Default 50, max 5000. |
| `display_name` | `string` | No | `""` | Human-readable label. Required: create. |
| `type` | `string` | No | `""` | 'string'/'number'/'boolean'/'json'/'datasource'/'secret'. Required: create. Immutable after. |
| `default_value` | `string` | No | `""` | Default value. Optional: create/update. |
| `value` | `string` | No | `""` | Current value (overrides default). Optional: create/update. On update, omit/empty = keep existing — use action='clear' to remove. |
| `description` | `string` | No | `""` | Description. Optional: create/update. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update', 'delete', 'clear'.",
      "type": "string",
      "default": ""
    },
    "variable_name": {
      "description": "Display/schema name with prefix (e.g. 'v4_ApiEndpoint'). Required: detail/update/delete/clear. Omit for create (derived from solution).",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Display/unique name or GUID. 'list': filter. 'create': REQUIRED (resolves publisher prefix).",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "List only. Default 50, max 5000.",
      "type": "integer",
      "default": 50
    },
    "display_name": {
      "description": "Human-readable label. Required: create.",
      "type": "string",
      "default": ""
    },
    "type": {
      "description": "'string'/'number'/'boolean'/'json'/'datasource'/'secret'. Required: create. Immutable after.",
      "type": "string",
      "default": ""
    },
    "default_value": {
      "description": "Default value. Optional: create/update.",
      "type": "string",
      "default": ""
    },
    "value": {
      "description": "Current value (overrides default). Optional: create/update. On update, omit/empty = keep existing — use action='clear' to remove.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Description. Optional: create/update.",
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

- Create an environment variable (definition plus optional current value) that apps, flows, or integrations read for configuration.
- Update the default or current value, display name, or description of an existing variable.
- Clear the current value so the variable reverts to its default, or delete a variable entirely.
- List variables (optionally filtered by solution) and inspect default/current values when moving configuration between environments via solutions.

## Notes

- Mutations (`create`/`update`/`delete`/`clear`) should be confirmed with the user first; `delete` is irreversible — it removes the current value record and then the definition, with no backup.
- `create` requires `solution_name` + `display_name` + `type`; the schema name is derived as `{publisher prefix}_{DisplayName without spaces}`, the reserved prefix `new` is blocked, and an existing display or schema name is rejected (use `update` instead). The definition is added to the named solution.
- `type` is immutable after create — delete and recreate the variable to change it.
- `update` with an empty `value` leaves the current value untouched; `clear` removes only the current value (definition and default remain).
- Secret-type values are masked as `(secret)` in every output (list, detail, and mutation results).
- All four mutations support dry-run (`[DryRun]` with the planned variable name, type, and masked values).

## Example

```json
{
  "action": "create",
  "display_name": "Api Endpoint",
  "type": "string",
  "default_value": "https://api.contoso.com",
  "solution_name": "all_in_one"
}
```

## Output

Success returns structured JSON (`ManageEnvironmentVariableResult`) with `action` (`created`/`updated`/`cleared`/`deleted`/`list`/`detail`), `variableName` (schema name), `displayName`, `type`, `defaultValue`/`currentValue` (secret-masked), `valueCleared` for clear, and `solutionName`/`isAddToSolution` for create; the first summary line is `[Success]`. Errors return `[Error]` with a `[Hint]` for a missing `solution_name`, the reserved `new` prefix, name collisions, invalid types, and unknown `variable_name`.

## Prompt Examples

- "Show me how to use `manage_environment_variable` to add a JSON settings variable to my solution."
- "Use `manage_environment_variable` to point the API endpoint variable at the staging URL."
- "Check the current and default values of my secret variable with `manage_environment_variable` and summarize what I should do next."

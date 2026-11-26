## Summary

| Field | Value |
|---|---|
| Tool name | `manage_function` |
| MCP title | `Manage Dataverse Power Fx functions` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageFunctionTool.cs` |
| Estimated token count | `~1048 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse Power Fx functions — Custom APIs linked to an FxExpression. Actions: 'list', 'detail', 'validate' (read-only) | 'invoke' (executes the function; may change data; never retried automatically after timeout). Authoring actions ('create', 'update', 'delete') are gated: the public API cannot yet bind input parameters to the formula (the fxexpression.parameters serialization format is not a published contract), and deleting the Custom API orphans the expression — use the maker portal Functions area or solution ALM for authoring. 'invoke' passes arguments converted per the declared signature; unknown names, missing required inputs, and non-scalar types are rejected.

WHEN TO USE:
- Discover Power Fx functions and inspect formula, signature, binding, and compile state
- Invoke a resolved function with typed arguments and read the real outputs

RELATED TOOLS:
- manage_custom_api (action='list' or 'detail') → every Custom API, with or without an expression
- get_solution_components → verify a function's solution membership
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'validate', 'invoke'. 'create'/'update'/'delete' are gated. |
| `function_name` | `string` | No | `""` | Display name, unique name, or GUID (customapiid) of the Custom API. Required: detail/validate/invoke. |
| `solution_name` | `string` | No | `""` | Unique/display name. 'list': filter by solution membership. |
| `definition_json` | `string` | No | `""` | validate only: DevKit definition JSON object serialized as a string. Required: displayName and formula (Power Fx record expression starting with '{'). Optional: description, inputs and outputs arrays of {name,type,description}, tableReferences array of up to 5 logical names. Types: boolean, datetime, decimal, float, integer, string. Checks structure and metadata; does not compile the formula. |
| `arguments_json` | `string` | No | `""` | 'invoke' only: JSON object of {"inputName": value} per the declared signature. |
| `record_id` | `string` | No | `""` | 'invoke' only: record GUID for entity-bound functions (bindingtype=Entity). |
| `max_records` | `integer` | No | `50` | 'list' only. ≤0 → 50, >500 → 500. |
| `include_managed` | `boolean` | No | `false` | 'list' only. Include managed (solution-imported) functions. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'validate', 'invoke'. 'create'/'update'/'delete' are gated.",
      "type": "string",
      "default": ""
    },
    "function_name": {
      "description": "Display name, unique name, or GUID (customapiid) of the Custom API. Required: detail/validate/invoke.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Unique/display name. 'list': filter by solution membership.",
      "type": "string",
      "default": ""
    },
    "definition_json": {
      "description": "validate only: DevKit definition JSON object serialized as a string. Required: displayName and formula (Power Fx record expression starting with '{'). Optional: description, inputs and outputs arrays of {name,type,description}, tableReferences array of up to 5 logical names. Types: boolean, datetime, decimal, float, integer, string. Checks structure and metadata; does not compile the formula.",
      "type": "string",
      "default": ""
    },
    "arguments_json": {
      "description": "'invoke' only: JSON object of {\"inputName\": value} per the declared signature.",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "'invoke' only: record GUID for entity-bound functions (bindingtype=Entity).",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "'list' only. ≤0 → 50, >500 → 500.",
      "type": "integer",
      "default": 50
    },
    "include_managed": {
      "description": "'list' only. Include managed (solution-imported) functions.",
      "type": "boolean",
      "default": false
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Inventory the Power Fx functions in an environment before refactoring — list them (optionally scoped to one solution via `solution_name`) and see binding type, bound entity, managed state, and status.
- Inspect one function's full graph before changing it: inputs/outputs with types and optionality, the stored formula, whether the platform has compiled it, and warnings (shared FxExpression steps, non-invokable input types).
- Sanity-check a DevKit function definition against live metadata — `validate` cross-checks `displayName`, `formula`, and input/output lists from `definition_json` against the Custom API and reports every mismatch as an issue.
- Run a function for real with `invoke`, passing typed arguments per the declared signature and reading the actual output values and duration.
- Decide where to author: the tool explains on the gated actions that authoring belongs in the maker portal or solution ALM.

## Notes

- Authoring actions (`create`, `update`, `delete`) are intentionally gated and always return an error with the reason (parameter binding is not a published contract; delete would orphan the linked FxExpression) — use the maker portal Functions area or solution ALM instead.
- `invoke` really executes the Custom API and may change data. On `TimeoutException` the tool returns an error telling you not to retry automatically — the first attempt may already have committed server-side. EntityCollection-bound functions (bindingtype=2) cannot be invoked.
- `invoke` arguments are converted per the declared signature; unknown argument names, missing required inputs, and non-scalar types are rejected with an error that points at `manage_function(action='detail')`.
- Dry-run mode: `invoke` returns a `[DryRun]` summary with `status: "not_executed"` and `invoked: false` instead of executing.
- `list` clamps `max_records` (<=0 becomes 50, >500 becomes 500) and reports `hasMore` when more candidates exist; `list` and `detail` exclude managed functions unless `include_managed=true`.
- Name resolution is fuzzy: ambiguous `function_name` matches return candidate functions (displayName/uniqueName/id) with a hint to re-call more specifically.
- `detail`/`validate` attach `warnings[]` for platform facts such as a missing linked FxExpression, `isfunction=false`, an FxExpression shared by multiple processing steps, and input types `invoke` cannot convert.

## Example

```json
{
  "action": "invoke",
  "function_name": "all_CalculateCreditScore",
  "arguments_json": "{\"accountid\": \"5f1cdfc5-2f9e-f111-b8dd-6045bd05941e\", \"threshold\": 700}",
  "record_id": "5f1cdfc5-2f9e-f111-b8dd-6045bd05941e"
}
```

## Output

Success returns structured JSON (`ManageFunctionResult`) with a `[Success]`-prefixed `summary` line plus action-specific fields: `list` returns `count`, `hasMore`, and a `functions[]` array (customApiId, uniqueName, bindingType, status); `detail`/`validate` return `functionName`, `inputs[]`/`outputs[]`, `expression`, `compiledPresent`, and `warnings[]`; `validate` adds `status` ("valid"/"invalid") and an `issues[]` list; `invoke` returns `status` ("executed"/"not_executed"), `invoked`, `invocationOutputs`, `durationMs`, and `customApiId`. Errors return `[Error]` text with a `[Hint]` (for example the authoring-gate message or "align arguments_json with the declared signature") and `IsError: true`.

## Prompt Examples

- "Show me how to use `manage_function` to invoke the CalculateCreditScore function on an account record and read its outputs."
- "Use `manage_function` to list every Power Fx function in the all_in_one solution, including managed ones."
- "Check the DevKitTestFunction with `manage_function` and summarize what I should do next if validation reports issues."

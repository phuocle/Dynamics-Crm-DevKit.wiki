## Summary

| Field | Value |
|---|---|
| Tool name | `get_solution_components` |
| MCP title | `List all components inside a solution` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetSolutionComponentsTool.cs` |
| Estimated token count | `~604 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List components in a Dataverse solution. Returns: solution info + count-per-type summary + detail (componentType, objectId, name). Full Entity components (rootComponentBehavior=0) listed as-is — use get_tables for sub-components. solution_name resolves Display Name contains first, then unique name contains; ambiguity returns IsError=true with candidates.

WHEN TO USE:
- Audit solution contents before packaging/deploying
- Find objectIds for plugins, web resources, workflows
- Identify unmanaged customizations before importing managed solutions

RELATED TOOLS:
- get_tables → entity/attribute metadata for sub-components
- get_plugins → plugin assembly/type/step detail
- manage_webresource → web resource detail
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `solution_name` | `string` | No | `""` | Solution unique/display name; multiple matches return choices. |
| `include_active_layers` | `boolean` | No | `false` | Add ActiveLayer (Yes/No) via msdyn_componentlayer. Active = unmanaged customization exists. |
| `active_layers_only` | `boolean` | No | `false` | Show only active-layer components; implies include_active_layers. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "solution_name": {
      "description": "Solution unique/display name; multiple matches return choices.",
      "type": "string",
      "default": ""
    },
    "include_active_layers": {
      "description": "Add ActiveLayer (Yes/No) via msdyn_componentlayer. Active = unmanaged customization exists.",
      "type": "boolean",
      "default": false
    },
    "active_layers_only": {
      "description": "Show only active-layer components; implies include_active_layers.",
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

- Audit the full component list of a solution before packaging, deploying, or handing it over.
- Collect objectIds for plugins, web resources, workflows, and other components so you can drill in with `get_plugins` or `manage_webresource`.
- Find which components carry an active (unmanaged) layer before importing a managed solution or planning an upgrade.
- Verify what a solution actually contains when you only know its display name.

## Notes

- `solution_name` is required; resolution is Display Name contains first, then unique name contains. Ambiguity returns `IsError=true` with the candidate list in `[Detail]` `solutionMatches`; hidden solutions (`isvisible=false`) are never resolved and report not-found by design.
- `include_active_layers=true` adds per-component `hasActiveLayer` and an `activeLayerCount` (queried via `msdyn_componentlayer` in ExecuteMultiple batches of 200); `active_layers_only=true` implies `include_active_layers` and filters the output to active-layer components only.
- Entities added with "Include All Components" (`rootComponentBehavior=0`) are listed as-is with `isFullEntity=true` and their logical names in `fullEntities` — call `get_tables` for their sub-components; the tool deliberately does not expand them.
- Component names are batch-resolved from metadata (entities, attributes, relationships, forms, views, web resources, and more); unrecognized component types appear as `Type_<id>` with name `(unresolved)`. The component list is paged in 5000-row chunks, so very large solutions are handled.
- Safe by design: environment variable value names are resolved through the linked definition only — the tool never queries or returns the `value` field, which may contain secrets. Read-only; validation and resolution errors follow the `[Error]`/`[Hint]` convention.

## Example

```json
{
  "solution_name": "DEVKIT_RIBBON",
  "include_active_layers": true
}
```

## Output

- Success returns structured JSON (`GetSolutionComponentsResult`): `solution` info (`solutionId`, `uniqueName`, `displayName`, `version`, `isManaged`, `publisherName`), `totalComponents`, a count-per-type `summary`, and `components[]` entries (`type`, `typeId`, `objectId`, `name`, optional `hasActiveLayer`/`isFullEntity`); the summary line is prefixed `[Success]`, e.g. `[Success] DEVKIT_RIBBON (devkit_ribbon): 1 components, 1 with active layers.`
- Ambiguous `solution_name` fails with `IsError=true`, `[Error]`/`[Hint]` text, and the candidates only in the `[Detail]` `solutionMatches` JSON; an empty `solution_name` returns a validation error with uniqueName/displayName examples.

## Prompt Examples

- "Show me how to use `get_solution_components` to audit everything inside our DevKit_Core solution."
- "Use `get_solution_components` to list the components with active layers in the managed solution we are about to import."
- "Check the contents of solution DEVKIT_RIBBON with `get_solution_components` and summarize what I should do next."

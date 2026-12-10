## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_metadata` |
| MCP title | `Inspect tables, solution components, layers, dependencies, PCF controls, pages, impact, or env diff` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectMetadataTool.cs` |
| Estimated token count | `~1221 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Inspect Dataverse static metadata catalogs. Always use resource='tables' for entity/attribute metadata (do NOT call execute_webapi with EntityDefinitions).

RESOURCES:
- 'tables' (default): list tables (name empty) or inspect attributes, relationships, keys, and formulas (detail_level='full')
- 'solution_components': list solution components with optional ActiveLayer checks
- 'component_layers': list solution layers for one component and identify unmanaged Active layer
- 'custom_controls': discover installed field/dataset PCF controls
- 'dependencies': inspect component dependencies (for_delete, dependent, required)
- 'pages': discover Custom/Generative Pages and Canvas Apps (canvasapp)
- 'impact': where-used blast radius for a table (name) or column (name + filter) across forms, views, formulas, plugins, workflows, keys, dependencies
- 'env_diff': compare two .env orgs (options.compare_env, scope='solution'|'table'|'env_vars'|'roles')

Optional read_instruction (name | sections):
- docs://schema_tools_guide | sections: dependencies, component_layers, table, column
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | No | `"tables"` | 'tables' (default), 'solution_components', 'component_layers', 'custom_controls', 'dependencies', 'pages', 'impact', or 'env_diff'. |
| `name` | `string, null` | No | `null` | Entity/solution/PCF/role name depending on resource. |
| `filter` | `string, null` | No | `null` | tables: list/attribute filter. impact: optional column logical/display name. |
| `detail_level` | `string` | No | - | tables detail only: 'compact' (default), 'standard', or 'full'. |
| `max_records` | `integer, null` | No | `null` | tables/pages list cap: 1-500 (default 100). |
| `options` | `object` | No | - | Resource options. tables: {custom_only, include_intersect, names, table_type ('standard'\|'virtual'\|'elastic'\|'activity')}. solution_components: {include_active_layers, active_layers_only}. component_layers: {component_type, object_id}. custom_controls: {name_match, kind, data_type}. dependencies: {component_type, object_id, mode}. pages: {kind, solution_name}. impact: {include_sdk_dependencies, include_forms, include_views, include_formulas, include_plugins, include_workflows, max_items_per_category}. env_diff: {compare_env, scope, target, include_active_layers}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "'tables' (default), 'solution_components', 'component_layers', 'custom_controls', 'dependencies', 'pages', 'impact', or 'env_diff'.",
      "type": "string",
      "default": "tables",
      "enum": [
        "tables",
        "solution_components",
        "component_layers",
        "custom_controls",
        "dependencies",
        "pages",
        "impact",
        "env_diff"
      ]
    },
    "name": {
      "description": "Entity/solution/PCF/role name depending on resource.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "filter": {
      "description": "tables: list/attribute filter. impact: optional column logical/display name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "detail_level": {
      "description": "tables detail only: 'compact' (default), 'standard', or 'full'.",
      "type": "string",
      "enum": [
        "compact",
        "standard",
        "full"
      ]
    },
    "max_records": {
      "description": "tables/pages list cap: 1-500 (default 100).",
      "type": [
        "integer",
        "null"
      ],
      "default": null
    },
    "options": {
      "description": "Resource options. tables: {custom_only, include_intersect, names, table_type ('standard'|'virtual'|'elastic'|'activity')}. solution_components: {include_active_layers, active_layers_only}. component_layers: {component_type, object_id}. custom_controls: {name_match, kind, data_type}. dependencies: {component_type, object_id, mode}. pages: {kind, solution_name}. impact: {include_sdk_dependencies, include_forms, include_views, include_formulas, include_plugins, include_workflows, max_items_per_category}. env_diff: {compare_env, scope, target, include_active_layers}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "custom_only": {
          "type": "boolean",
          "description": "tables. Include only custom tables.",
          "default": false
        },
        "include_intersect": {
          "type": "boolean",
          "description": "tables. Include many-to-many intersect tables.",
          "default": false
        },
        "names": {
          "type": "string",
          "description": "tables. Comma-separated table logical names."
        },
        "table_type": {
          "type": "string",
          "description": "tables. Filter by standard, virtual, elastic, or activity."
        },
        "include_active_layers": {
          "type": "boolean",
          "description": "solution_components or env_diff. Inspect unmanaged active layers.",
          "default": false
        },
        "active_layers_only": {
          "type": "boolean",
          "description": "solution_components. Return only components with an active layer.",
          "default": false
        },
        "component_type": {
          "type": "integer",
          "description": "component_layers or dependencies. Positive component type code."
        },
        "object_id": {
          "type": "string",
          "description": "component_layers or dependencies. Component GUID."
        },
        "mode": {
          "type": "string",
          "description": "dependencies. Use for_delete, dependent, or required.",
          "default": "for_delete"
        },
        "name_match": {
          "type": "string",
          "description": "custom_controls. How to match a PCF control name.",
          "default": "contains"
        },
        "kind": {
          "type": "string",
          "description": "custom_controls or pages. Filter by control or page kind."
        },
        "data_type": {
          "type": "string",
          "description": "custom_controls. Filter by supported column type."
        },
        "solution_name": {
          "type": "string",
          "description": "pages. Solution display or unique name."
        },
        "include_sdk_dependencies": {
          "type": "boolean",
          "description": "impact. Include Dataverse SDK dependencies.",
          "default": true
        },
        "include_forms": {
          "type": "boolean",
          "description": "impact. Include form references.",
          "default": true
        },
        "include_views": {
          "type": "boolean",
          "description": "impact. Include view references.",
          "default": true
        },
        "include_formulas": {
          "type": "boolean",
          "description": "impact. Include formula references.",
          "default": true
        },
        "include_plugins": {
          "type": "boolean",
          "description": "impact. Include plug-in step references.",
          "default": true
        },
        "include_workflows": {
          "type": "boolean",
          "description": "impact. Include workflow references.",
          "default": true
        },
        "max_items_per_category": {
          "type": "integer",
          "description": "impact. Limit results per category.",
          "default": 50
        },
        "compare_env": {
          "type": "string",
          "description": "env_diff. Destination environment group ID or alias."
        },
        "scope": {
          "type": "string",
          "description": "env_diff. Use solution, table, env_vars, or roles."
        },
        "target": {
          "type": "string",
          "description": "env_diff. Solution, table, or role selector for the selected scope."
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
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- List Dataverse tables or inspect a table's columns, 1:N/N:1/N:N relationships, alternate keys, and formula dependencies (`resource: "tables"`).
- Inspect components inside a solution (`solution_components`), inspect solution layers and unmanaged Active Layers (`component_layers`), or check deletion/required/dependent dependencies (`dependencies`).
- Discover installed PCF custom controls (`custom_controls`), Custom/Generative Pages and Canvas Apps (`pages`), perform Where-Used blast-radius analysis (`impact`), or diff two configured `.env` environments (`env_diff`).

## Notes

- Always prefer `inspect_metadata(resource='tables')` over `execute_webapi` with `EntityDefinitions` (which is blocked/redirected).
- `tables` supports `detail_level`: `'compact'` (default), `'standard'`, or `'full'` (includes full attributes, relationships, keys, and formulas); `options.table_type` filters by `'standard'`, `'virtual'`, `'elastic'`, or `'activity'`.
- `component_layers` and `dependencies` require positive integer `options.component_type` and GUID `options.object_id` (from `solution_components`). `dependencies` supports `options.mode`: `'for_delete'` (default), `'dependent'`, or `'required'`.
- `impact` analyzes a table (`name`) or column (`name` + `filter`) across forms, views, charts, formulas, plug-ins, workflows, relationships, alternate keys, and SDK dependencies.
- `env_diff` compares the active environment against `options.compare_env` (another `.env` group ID or alias) for `options.scope` in `'solution'`, `'table'`, `'env_vars'`, or `'roles'`.
- Optional instruction guide via `read_instruction`: `docs://schema_tools_guide` (sections: `dependencies`, `component_layers`, `table`, `column`).
- Replaces the former standalone tools `get_tables`, `get_solution_components`, and `get_custom_controls` (and adds `component_layers`, `dependencies`, `pages`, `impact`, and `env_diff`).

## Example

```json
{
  "resource": "tables",
  "name": "account",
  "detail_level": "standard"
}
```

## Output

Returns a structured JSON object containing table summaries or full table metadata, solution component lists (with optional Active Layer indicators), layer stacks, dependency lists, PCF control definitions, page/canvas app listings, categorized Where-Used impact findings, or cross-environment diff results.

## Prompt Examples

- "Use `inspect_metadata` to inspect the `account` table with `detail_level='full'` and summarize its custom columns, alternate keys, and relationships."
- "Run a Where-Used impact analysis on `account.new_creditlimit` with `inspect_metadata` (`resource='impact'`) before modifying the column."
- "Compare solution `ContosoCore` between my default dev org and `uat` using `inspect_metadata` (`resource='env_diff'`)."

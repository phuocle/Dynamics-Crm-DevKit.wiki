## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_metadata` |
| MCP title | Inspect tables, solution components, layers, dependencies, PCF controls, impact, or env diff |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectMetadataTool.cs` |
| Estimated token count | ~1424 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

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

Read docs://schema_tools_guide (sections: dependencies, component_layers, table, column) for schema rules.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | No | `"tables"` | 'tables' (default), 'solution_components', 'component_layers', 'custom_controls', 'dependencies', 'pages', 'impact', or 'env_diff'. |
| `name` | `string \| null` | No | `null` | Entity/solution/PCF/role name depending on resource. |
| `filter` | `string \| null` | No | `null` | tables: list/attribute filter. impact: optional column logical/display name. |
| `detail_level` | `string` | No | - | tables detail only: 'compact' (default), 'standard', or 'full'. |
| `max_records` | `integer \| null` | No | `null` | tables/pages list cap: 1-500 (default 100). |
| `options` | `object` | No | - | Resource options. tables: {custom_only, include_intersect, names, table_type ('standard'\|'virtual'\|'elastic'\|'activity')}. solution_components: {include_active_layers, active_layers_only}. component_layers: {component_type, object_id}. custom_controls: {name_match, kind, data_type}. dependencies: {component_type, object_id, mode}. pages: {kind, solution_name}. impact: {include_sdk_dependencies, include_forms, include_views, include_formulas, include_plugins, include_workflows, max_items_per_category}. env_diff: {compare_env, scope, target, include_active_layers}. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `instructions_for_manage_app` | `docs://instructions_for_manage_app` | `text/markdown` | Inferred from source. Rules and examples for managing model-driven apps and app navigation through manage_ui(resource='app'). Read this before creating or modifying model-driven apps, sitemaps, or app navigation. |
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | Referenced by tool metadata. Rules, type matrices, and immutable property lists for schema tools. Read before complex table, column, or relationship changes and when resolving schema errors. |
| `formxml_schema` | `schema://formxml` | `application/xml` | Inferred from source. Returns the XML schema defining the structure of Dataverse forms. FormType is the root element. Structure: form > tabs > tab > columns > column > sections > section > rows > row > cell > control. Read this schema before creating or modifying FormXML. |

## When To Use

Inspect schema and solution metadata before making or reviewing changes.

## Notes

- Use name for a table or solution selector, and options for resource-specific inputs. Set detail_level to full when inspecting formula dependencies or the complete schema.
- With env_diff, select the base group with env and the comparison group with options.compare_env.

## Example

```json
{
  "resource": "tables",
  "name": "account",
  "detail_level": "full"
}
```

```json
{
  "resource": "custom_controls",
  "filter": "PowerAppsOneGrid"
}
```

```json
{
  "resource": "env_diff",
  "env": "dev",
  "options": {
    "compare_env": "uat",
    "scope": "table",
    "target": "account"
  }
}
```

## Output

Returns metadata specific to the resource, including table attributes and formula dependencies, solution components or layer stacks, PCF controls, dependency lists, impact findings, or environment differences.

## Prompt Examples

- "Show the attributes and relationships on Account."
- "Find the installed Power Apps grid control."
- "Compare the Account schema across dev and UAT."

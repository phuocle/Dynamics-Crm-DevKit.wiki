## Summary

| Field | Value |
|---|---|
| Tool name | `inspect_metadata` |
| MCP title | `Inspect tables, solution components, layers, dependencies, PCF controls, pages, impact, or env diff` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/InspectMetadataTool.cs` |
| Estimated token count | `~1537 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Inspect Dataverse metadata. For entities/attributes use resource='tables', never execute_webapi EntityDefinitions.
- 'tables' (default): list or detail by top-level name, filter, detail_level (compact|standard|full), max_records. Table detail includes published capabilities, draftCapabilities and pendingPublish for one-way flags. Full includes formulas. Virtual detail includes table.virtual_events when configured. Pass options.action='get_auto_number_seed' with name and options.attribute_name to read an autonumber column's environment seed, or options.action='get_labels' (with optional attribute_name, option_value, lcids) to read localized labels per LCID.
- 'solution_components': filter by options.component_type, check ActiveLayer
- 'component_layers': layer order and unmanaged Active layer (opt-in options.include_changes / include_component_json / max_json_chars)
- 'virtual_providers': read-only entitydataprovider, entitydatasource, and virtual table catalog (list_providers | list_sources | detail; never exposes connection secrets)
- 'custom_controls': field/dataset PCF
- 'dependencies': component dependencies
- 'pages': Custom/Generative Pages and Canvas Apps
- 'impact': table (name) or column (name + filter) references
- 'env_diff': compare two .env orgs via options.compare_env and scope
Optional read_instruction (name | sections):
- docs://schema_tools_guide | sections: dependencies, component_layers; table; column
Choices/keys: manage_schema. Solutions: manage_admin.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | No | `"tables"` | - |
| `name` | `string | null` | No | `null` | Table/solution/PCF/role |
| `filter` | `string | null` | No | `null` | tables: limit attributes by prefix or comma-separated names. impact: column display/logical name |
| `detail_level` | `string` | No | - | tables: default compact. standard adds options, lookup targets, maxLength, relationships |
| `max_records` | `integer | null` | No | `null` | tables/pages: 1-500 (default 100) |
| `options` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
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
        "env_diff",
        "virtual_providers"
      ]
    },
    "name": {
      "description": "Table/solution/PCF/role",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "filter": {
      "description": "tables: limit attributes by prefix or comma-separated names. impact: column display/logical name",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "detail_level": {
      "description": "tables: default compact. standard adds options, lookup targets, maxLength, relationships",
      "type": "string",
      "enum": [
        "compact",
        "standard",
        "full"
      ]
    },
    "max_records": {
      "description": "tables/pages: 1-500 (default 100)",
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
        "custom_only": {
          "type": "boolean",
          "description": "tables",
          "default": false
        },
        "include_intersect": {
          "type": "boolean",
          "description": "tables",
          "default": false
        },
        "names": {
          "type": "string",
          "description": "tables: CSV logical names"
        },
        "table_type": {
          "type": "string",
          "description": "tables",
          "enum": [
            "standard",
            "virtual",
            "elastic",
            "activity"
          ]
        },
        "include_relationships": {
          "type": "boolean",
          "description": "tables detail: false omits relationships",
          "default": true
        },
        "action": {
          "type": "string",
          "description": "tables: 'get_auto_number_seed'|'get_labels'; virtual_providers: 'list_providers'|'list_sources'|'detail'",
          "enum": [
            "get_auto_number_seed",
            "get_labels",
            "list_providers",
            "list_sources",
            "detail"
          ]
        },
        "attribute_name": {
          "type": "string",
          "description": "tables (get_auto_number_seed/get_labels): column logical name"
        },
        "option_value": {
          "type": "integer",
          "description": "tables (get_labels): option integer value"
        },
        "lcids": {
          "type": "array",
          "items": {
            "type": "integer"
          },
          "description": "tables (get_labels): filter LCIDs"
        },
        "provider_id": {
          "type": "string",
          "description": "virtual_providers: EntityDataProvider GUID"
        },
        "data_source_id": {
          "type": "string",
          "description": "virtual_providers: EntityDataSource / datasource record GUID"
        },
        "include_sources": {
          "type": "boolean",
          "description": "virtual_providers: include datasource records (no secrets)",
          "default": true
        },
        "include_virtual_tables": {
          "type": "boolean",
          "description": "virtual_providers: include linked virtual tables",
          "default": true
        },
        "include_active_layers": {
          "type": "boolean",
          "description": "solution_components/env_diff: unmanaged layers",
          "default": false
        },
        "active_layers_only": {
          "type": "boolean",
          "description": "solution_components",
          "default": false
        },
        "component_type": {
          "type": [
            "integer",
            "string",
            "array",
            "null"
          ],
          "description": "component_layers/dependencies: one integer. solution_components: optional code, CSV or array (1=Entity, 60=SystemForm, 61=WebResource).",
          "minimum": 1,
          "maximum": 2147483647,
          "pattern": "^\\s*\\+?0*[1-9][0-9]*(?:\\s*,\\s*\\+?0*[1-9][0-9]*)*\\s*$",
          "minItems": 1,
          "items": {
            "type": [
              "integer",
              "string"
            ],
            "minimum": 1,
            "maximum": 2147483647,
            "pattern": "^\\s*\\+?0*[1-9][0-9]*\\s*$"
          }
        },
        "object_id": {
          "type": "string",
          "description": "component_layers/dependencies: component GUID"
        },
        "include_changes": {
          "type": "boolean",
          "description": "component_layers: opt-in read msdyn_changes per layer",
          "default": false
        },
        "include_component_json": {
          "type": "boolean",
          "description": "component_layers: opt-in read msdyn_componentjson per layer",
          "default": false
        },
        "max_json_chars": {
          "type": "integer",
          "description": "component_layers: max chars per JSON field before truncation",
          "default": 8000,
          "minimum": 1
        },
        "mode": {
          "type": "string",
          "description": "dependencies",
          "default": "for_delete",
          "enum": [
            "for_delete",
            "dependent",
            "required"
          ]
        },
        "name_match": {
          "type": "string",
          "description": "custom_controls",
          "default": "contains",
          "enum": [
            "contains",
            "prefix",
            "exact"
          ]
        },
        "kind": {
          "type": "string",
          "description": "custom_controls: field/dataset. Other values: pages",
          "enum": [
            "field",
            "dataset",
            "all",
            "custom_page",
            "generative_page",
            "canvas_app"
          ]
        },
        "data_type": {
          "type": "string",
          "description": "custom_controls: supported type"
        },
        "solution_name": {
          "type": "string",
          "description": "pages: display/unique name"
        },
        "include_sdk_dependencies": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "include_forms": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "include_views": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "include_formulas": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "include_plugins": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "include_workflows": {
          "type": "boolean",
          "description": "impact",
          "default": true
        },
        "max_items_per_category": {
          "type": "integer",
          "description": "impact",
          "default": 50
        },
        "compare_env": {
          "type": "string",
          "description": "env_diff destination ID/alias"
        },
        "scope": {
          "type": "string",
          "description": "env_diff",
          "default": "solution",
          "enum": [
            "solution",
            "table",
            "env_vars",
            "roles"
          ]
        },
        "target": {
          "type": "string",
          "description": "env_diff selector for scope"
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
  "if": {
    "required": [
      "resource"
    ],
    "properties": {
      "resource": {
        "const": "solution_components"
      }
    }
  },
  "else": {
    "properties": {
      "options": {
        "properties": {
          "component_type": {
            "type": "integer"
          }
        }
      }
    }
  }
}
```

## Related MCP Resources

This tool does not require any MCP resources.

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

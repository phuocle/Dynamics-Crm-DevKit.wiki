## Summary

| Field | Value |
|---|---|
| Tool name | `manage_chart` |
| MCP title | `Manage Dataverse system charts` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageChartTool.cs` |
| Estimated token count | `~1299 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse system charts: list/detail/create/update/rename/set_default/undo. Chart FetchXML is built from entity metadata, without a view binding.

Create defaults to Pie with statecode and importsequencenumber/count unless measures alter the default. Pie or any create with measures/filter requires confirmation; inspect the plan and call again with confirmed=true only after user approval. undo takes the update result backupPath in presentationdescription.

Read docs://schema_tools_guide for chart defaults, multi-series and confirmation workflow.

WHEN TO USE:
- List or inspect system charts of an entity
- Create a chart from group-by/aggregate columns, update chart type or columns, rename, set the entity default chart
- Restore a chart from a .chart.json backup written by update (undo)

RELATED TOOLS:
- get_tables → column logical names for group_by_column/aggregate_column
- publish_customizations → batch publish after multiple metadata changes
- manage_view → views; execute_webapi → raw savedqueryvisualization access
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update', 'rename', 'set_default', 'undo'. |
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name (e.g. 'Account' or 'account'). Required for list/create. |
| `chart_id` | `string` | No | `""` | Chart GUID. detail/update/set_default also accept a uniquely identifying chart_name. rename uses chart_id to identify the chart. undo restores from the backup in presentationdescription. |
| `chart_name` | `string` | No | `""` | create: new chart name. detail/update/set_default: lookup by name when chart_id is omitted. rename: new name; chart_id identifies the chart. |
| `chart_type` | `string` | No | `""` | Chart type: Column, Bar, Line, Pie, Doughnut, Funnel, Area, Bubble, Radar. Create default: Column for multiple measures, otherwise Pie. |
| `group_by_column` | `string` | No | `""` | Category / group-by attribute logical name or display name. Pie default: statecode. |
| `aggregate_column` | `string` | No | `""` | Legend / measure attribute logical name or display name. Pie default: importsequencenumber. |
| `aggregate_type` | `string` | No | `"count"` | Aggregation type: 'count' (default), 'countcolumn', 'sum', 'avg', 'min', 'max'. |
| `measures` | `string` | No | `""` | Multi-measure series: 'column:aggregate_type[:label]; ...' (e.g. 'estimatedvalue:sum:Revenue; importsequencenumber:count'). Mutually exclusive with aggregate_column/aggregate_type. Optional label becomes the series legend name. |
| `filter` | `string` | No | `""` | Structured datadescription filter: 'field op value; ...'. Operators: =, !=, >, >=, <, <=, like, in (comma-separated list), null, not-null. Example: 'statecode=0; estimatedvalue>1000000'. |
| `presentationdescription` | `string` | No | `""` | Custom presentation Chart XML override (create/update). For undo: path to the .chart.json backup file from {workspace}/.devkit/manage_chart/{entity}/. |
| `description` | `string` | No | `""` | Chart description text. |
| `solution_name` | `string` | No | `""` | Optional solution unique/display name. When provided and non-empty, chart is added to the solution after create/update. |
| `validate` | `boolean` | No | `true` | Validate XML syntax and chart types before saving. |
| `publish` | `boolean` | No | `true` | Publish entity after create/update/rename/set_default/undo so changes become visible. Default: true. Set false to batch-publish later via publish_customizations. |
| `confirmed` | `boolean` | No | `false` | create: Pie charts and charts with measures or filter return needs_confirmation when false. Set true after the user approves the returned plan, with the same inputs. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update', 'rename', 'set_default', 'undo'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity Display Name or logical name (e.g. 'Account' or 'account'). Required for list/create.",
      "type": "string",
      "default": ""
    },
    "chart_id": {
      "description": "Chart GUID. detail/update/set_default also accept a uniquely identifying chart_name. rename uses chart_id to identify the chart. undo restores from the backup in presentationdescription.",
      "type": "string",
      "default": ""
    },
    "chart_name": {
      "description": "create: new chart name. detail/update/set_default: lookup by name when chart_id is omitted. rename: new name; chart_id identifies the chart.",
      "type": "string",
      "default": ""
    },
    "chart_type": {
      "description": "Chart type: Column, Bar, Line, Pie, Doughnut, Funnel, Area, Bubble, Radar. Create default: Column for multiple measures, otherwise Pie.",
      "type": "string",
      "default": ""
    },
    "group_by_column": {
      "description": "Category / group-by attribute logical name or display name. Pie default: statecode.",
      "type": "string",
      "default": ""
    },
    "aggregate_column": {
      "description": "Legend / measure attribute logical name or display name. Pie default: importsequencenumber.",
      "type": "string",
      "default": ""
    },
    "aggregate_type": {
      "description": "Aggregation type: 'count' (default), 'countcolumn', 'sum', 'avg', 'min', 'max'.",
      "type": "string",
      "default": "count"
    },
    "measures": {
      "description": "Multi-measure series: 'column:aggregate_type[:label]; ...' (e.g. 'estimatedvalue:sum:Revenue; importsequencenumber:count'). Mutually exclusive with aggregate_column/aggregate_type. Optional label becomes the series legend name.",
      "type": "string",
      "default": ""
    },
    "filter": {
      "description": "Structured datadescription filter: 'field op value; ...'. Operators: =, !=, >, >=, <, <=, like, in (comma-separated list), null, not-null. Example: 'statecode=0; estimatedvalue>1000000'.",
      "type": "string",
      "default": ""
    },
    "presentationdescription": {
      "description": "Custom presentation Chart XML override (create/update). For undo: path to the .chart.json backup file from {workspace}/.devkit/manage_chart/{entity}/.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Chart description text.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Optional solution unique/display name. When provided and non-empty, chart is added to the solution after create/update.",
      "type": "string",
      "default": ""
    },
    "validate": {
      "description": "Validate XML syntax and chart types before saving.",
      "type": "boolean",
      "default": true
    },
    "publish": {
      "description": "Publish entity after create/update/rename/set_default/undo so changes become visible. Default: true. Set false to batch-publish later via publish_customizations.",
      "type": "boolean",
      "default": true
    },
    "confirmed": {
      "description": "create: Pie charts and charts with measures or filter return needs_confirmation when false. Set true after the user approves the returned plan, with the same inputs.",
      "type": "boolean",
      "default": false
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | The tool description says to read docs://schema_tools_guide for chart defaults, multi-measure syntax, and the confirmation workflow. |

## When To Use

- List or inspect the system charts of an entity, including the raw `datadescription`/`presentationdescription` XML on detail.
- Create a chart from group-by/aggregate columns or a multi-measure series string without hand-writing Chart XML — both XML parts are built from entity metadata.
- Update a chart's type, columns, or filter, rename it, or make it the entity's default chart.
- Restore the previous chart XML from the `.chart.json` backup written by the last update (`action='undo'`).

## Notes

- Confirmation gate: create returns a Success with `status: "needs_confirmation"` (not an error) for Pie charts and any create that uses `measures` or `filter`; show the plan to the user, then re-call with `confirmed=true` and identical inputs.
- Defaults: Pie with category `statecode` and legend `importsequencenumber`/`count` unless measures alter them; multi-measure charts default to `chart_type=Column`, and Pie/Doughnut/Funnel are rejected for multi-measure input (single-measure types).
- `validate=true` (default) checks the generated datadescription/presentationdescription XML before saving; validation errors block the save and surface the first error in the `[Error]` text.
- `update` always writes a `.chart.json` backup under `.devkit/manage_chart/{entity}/` before mutating and returns its path as `backupPath`; `undo` reads that path from `presentationdescription`, restores both XML parts, and re-publishes.
- `create`/`update`/`rename`/`set_default`/`undo` publish the entity by default (`publish=true`); set `publish=false` to batch-publish later via `publish_customizations`.
- `solution_name` adds the chart to the solution after create/update; chart lookups accept a GUID or a uniquely identifying name, and dry-run is supported for create/update/undo.

## Example

```json
{
  "action": "create",
  "entity_name": "account",
  "chart_name": "Accounts by Industry",
  "chart_type": "Pie",
  "group_by_column": "industrycode",
  "aggregate_column": "revenue",
  "aggregate_type": "sum",
  "confirmed": true
}
```

## Output

Success returns structured JSON (`UpsertChartResult`) with `action`, `entity`, `chartId`/`chartName`, `chartType`, `category`/`legend`/`aggregateType` or `measures[]`, `filter`, `defaultsApplied`, `status` (`needs_confirmation` | `created` | `updated` | ...), `needsConfirmation`, `backupPath`, `validated`, and `published`; the first summary line is `[Success]`. The `needs_confirmation` result is a normal Success carrying the plan text to show the user; errors return `[Error]` with a `[Hint]` for invalid GUIDs, single-measure violations, validation failures, and missing backup files.

## Prompt Examples

- "Show me how to use `manage_chart` to build a revenue-by-industry pie chart for Account."
- "Use `manage_chart` to switch my open-opportunities chart from Pie to Column."
- "Check the existing system charts on Opportunity with `manage_chart` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_app` |
| MCP title | `Manage model-driven apps` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAppTool.cs` |
| Estimated token count | `~1154 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
List, inspect, create, update, and validate model-driven apps, edit app sitemap navigation, or restore an app from a .app.json backup.

WHEN TO USE:
- List/inspect model-driven apps, or create/update app metadata (name, description, icon)
- Apply app-scoped sitemap navigation operations, validate an app, or restore from a .app.json backup (undo) — the result's backupPath points to the pre-change snapshot; pass it as operations to action='undo' to restore
- Read docs://instructions_for_manage_app before update_navigation for operation fields, positions, and examples.
- App is resolved by Display Name first, then unique name/GUID; ambiguous Display Names return the candidates

RELATED TOOLS:
- get_solution_components → solution names for create
- publish_customizations → publish other components (manage_app mutations auto-publish the app)
- execute_webapi → blocked for appmodule/sitemap/appmodulecomponent; use this tool instead
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `"detail"` | 'list', 'detail', 'create', 'update', 'update_navigation', 'validate', or 'undo'. |
| `app` | `string` | No | `""` | App display name, unique name, or GUID. Required for detail/update/update_navigation/validate/undo. |
| `app_name` | `string` | No | `""` | list only. App display/unique name contains filter. |
| `solution_name` | `string` | No | `""` | Required for create. Used to resolve the solution publisher prefix. |
| `display_name` | `string` | No | `""` | Required for create. Optional for update. |
| `unique_name` | `string` | No | `""` | Optional for create. The solution publisher prefix is always prepended (e.g. 'MyApp' with solution all_in_one becomes 'all_MyApp'). If empty, derived from display_name. |
| `description` | `string` | No | `""` | Optional for create/update. |
| `icon_webresource` | `string` | No | `""` | Optional app icon web resource name or GUID. |
| `operations` | `string` | No | `""` | update_navigation accepts a JSON array serialized as a string. Item targets are `entity`, `url`, `dashboard_id` (`default_dashboard`), or `webresource`. Dashboard and WebResource items accept an SVG web resource as `icon`. Undo accepts the .app.json backup path. |
| `max_records` | `integer` | No | `100` | list only. 1-500. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update', 'update_navigation', 'validate', or 'undo'.",
      "type": "string",
      "default": "detail"
    },
    "app": {
      "description": "App display name, unique name, or GUID. Required for detail/update/update_navigation/validate/undo.",
      "type": "string",
      "default": ""
    },
    "app_name": {
      "description": "list only. App display/unique name contains filter.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Required for create. Used to resolve the solution publisher prefix.",
      "type": "string",
      "default": ""
    },
    "display_name": {
      "description": "Required for create. Optional for update.",
      "type": "string",
      "default": ""
    },
    "unique_name": {
      "description": "Optional for create. The solution publisher prefix is always prepended (e.g. 'MyApp' with solution all_in_one becomes 'all_MyApp'). If empty, derived from display_name.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Optional for create/update.",
      "type": "string",
      "default": ""
    },
    "icon_webresource": {
      "description": "Optional app icon web resource name or GUID.",
      "type": "string",
      "default": ""
    },
    "operations": {
      "description": "update_navigation: JSON array serialized as a string. add_item/update_item targets: entity, url, dashboard_id (alias default_dashboard), or webresource. Dashboard and WebResource items accept icon (SVG web resource name, $webresource: reference, or /WebResources/ path). See docs://instructions_for_manage_app for examples. undo: .app.json backup file path from result.backupPath.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "list only. 1-500.",
      "type": "integer",
      "default": 100
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `instructions_for_manage_app` | `docs://instructions_for_manage_app` | `text/markdown` | The tool description says to read docs://instructions_for_manage_app before update_navigation for the operation contract, fields, positions, and examples. |

## When To Use

- List or inspect model-driven apps, including the sitemap navigation tree and the app's components, before making changes.
- Create a new model-driven app inside a solution — a starter sitemap plus account components are generated, XSD-validated, and published automatically.
- Edit app navigation with app-scoped operations (areas, groups, subareas) via `action='update_navigation'` instead of editing sitemap XML by hand.
- Add or update a table, URL, system dashboard, or web resource item. See `docs://instructions_for_manage_app` for request examples.
- Dashboard items use `Url="/workplace/home_dashboards.aspx"` and an unbraced GUID in `DefaultDashboard`. To repair a previous Dashboard entry, run `update_item` with its existing `dashboard_id`.
- Set a Dashboard or WebResource item's navigation icon with `add_item` or `update_item` by passing the name of an existing SVG web resource, its `$webresource:` reference, or its `/WebResources/` path. Both `VectorIcon` and `Icon` store the `/WebResources/` path. App detail prefers `VectorIcon` and falls back to `Icon`.
- Update app metadata (display name, description, icon) or run `action='validate'` to review validation errors and warnings without changing anything.
- Roll back a navigation or metadata change by passing the returned `backupPath` (.app.json snapshot) to `action='undo'`.

## Notes

- Apps are resolved by Display Name first, then unique name/GUID; ambiguous Display Names return the candidate list instead of guessing.
- `create`, `update`, `update_navigation`, and `undo` attempt to publish after saving. `published: true` confirms that publish succeeded. If publish fails after saving, the response includes `published: false`, a status ending in `_publish_failed`, and a `nextStep` for retrying publish.
- `list`, `detail`, and `validate` omit `published` because these actions do not check the app's publication state.
- `update` and `update_navigation` snapshot the pre-change state to a `.app.json` backup and return its path as `backupPath`; `undo` validates the backup file kind and re-validates the backup sitemap against the XSD before restoring, then publishes and writes a fresh snapshot of the state being replaced.
- `update_navigation` validates targets and SiteMap XML before writing. Dashboards are associated with the app as needed. Web resources use the SiteMap dependency and are also added as app components where type `61` is available. When navigation and the requested components are already present, the status is `no_changes` and publish is skipped.
- `update_navigation` sends the app and SiteMap IDs in one `PublishXml` request. An SVG referenced as a navigation icon requires no additional app component.
- `create` requires `solution_name` + `display_name`; the unique name is prefixed with the solution publisher prefix (capped at 40 chars) and must not already exist.
- All mutating actions support dry-run (`[DryRun]` "Would ..." with the plan); invalid actions return the full valid-values list in the `[Hint]`.

## Example

```json
{
  "action": "update_navigation",
  "app": "Order MCP App",
  "operations": "[{\"action\":\"add_group\",\"area\":\"area_default\",\"id\":\"group_sales\",\"title\":\"Sales\"}]"
}
```

## Output

Success returns structured JSON (`ManageAppResult`) with `action`, `status`, `appModuleId`/`appModuleIdUnique`, `appName`, `uniqueName`, `siteMapId`, `navigationTree`/`navigationAreas` (detail), `validationErrors`/`validationWarnings`, `backupPath` for mutations, `published`, and per-navigation fields (`operationsCount`, `changedOperations`, `noOpOperations`, `operationSummaries`); the summary's first line is `[Success]`. Resolution/validation failures return `[Error]` with a `[Hint]` plus a `blocked_*` status and structured error lists.

## Prompt Examples

- "Show me how to use `manage_app` to add a Sales area group to my app's navigation."
- "Use `manage_app` to create a new model-driven app in the all_in_one solution."
- "Check the validation warnings of my model-driven app with `manage_app` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_view` |
| MCP title | `Manage entity views` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageViewTool.cs` |
| Estimated token count | `~1250 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage views (savedquery/userquery). Actions: 'list', 'detail' (read-only) | 'create', 'update', 'rename', 'set_default', 'undo' (mutations).

WHEN TO USE:
- List or inspect views of an entity (system savedquery or personal userquery, scoped by is_personal_view; use detail for XML) — always list/detail BEFORE editing
- Create/update a view from FetchXML — grid columns are auto-generated from it (follow attribute order, width by data type); patch cell attributes, rename, set the default public view. Created views are always Public (querytype=0)
- QuickFind views: searchable fields are <condition> in <filter isquickfindfields="1">; grid columns are display only
- Restore a view from a backup pair written by update/rename/undo (undo) — the result's fetchXmlBackupPath + layoutXmlBackupPath point to the pre-change backup; pass both to action='undo' to restore

Read docs://instructions_for_views before creating or changing views, especially layout cell attributes and icon/tooltip functions.

RELATED TOOLS:
- get_tables → column logical names for FetchXML attributes/conditions
- execute_fetchxml → test a FetchXML before putting it into a view
- manage_form → entity forms; publish_customizations → batch publish; execute_webapi → raw savedquery access
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update', 'rename', 'set_default', 'undo'. |
| `entity_name` | `string` | No | `""` | Entity Display/logical name (Display Name resolved first). |
| `view_id` | `string` | No | `""` | GUID. Required: detail/update/rename/undo. |
| `view_name` | `string` | No | `""` | Name contains. 1 match → auto-select; multiple → returns candidates, use view_id. |
| `is_personal_view` | `boolean` | No | `false` | false = system views (savedquery), true = personal views (userquery) — scopes list and view_name resolution. |
| `fetchxml` | `string` | No | `""` | create/update: FetchXML — grid columns are auto-generated from it (follow attribute order, width by data type). undo: .fetchxml.xml backup file path (pass layoutxml too). |
| `layoutxml` | `string` | No | `""` | undo only: .layoutxml.xml backup file path — required together with fetchxml to restore the pair verbatim. |
| `cell_updates_json` | `string` | No | `""` | update: JSON array serialized as a string, e.g. [{"cell_name":"name","set_attributes":{"ishidden":"1"}}]. Each item must carry set_attributes, remove_attributes (JSON array of attribute names to detach, e.g. [{"cell_name":"iconRendererProvider","remove_attributes":["imageproviderwebresource"]}]), or both. Patch layout cell attributes without changing FetchXML; do not combine with fetchxml. Read docs://instructions_for_views for supported attributes and icon/tooltip contracts. |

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
      "description": "Entity Display/logical name (Display Name resolved first).",
      "type": "string",
      "default": ""
    },
    "view_id": {
      "description": "GUID. Required: detail/update/rename/undo.",
      "type": "string",
      "default": ""
    },
    "view_name": {
      "description": "Name contains. 1 match → auto-select; multiple → returns candidates, use view_id.",
      "type": "string",
      "default": ""
    },
    "is_personal_view": {
      "description": "false = system views (savedquery), true = personal views (userquery) — scopes list and view_name resolution.",
      "type": "boolean",
      "default": false
    },
    "fetchxml": {
      "description": "create/update: FetchXML — grid columns are auto-generated from it (follow attribute order, width by data type). undo: .fetchxml.xml backup file path (pass layoutxml too).",
      "type": "string",
      "default": ""
    },
    "layoutxml": {
      "description": "undo only: .layoutxml.xml backup file path — required together with fetchxml to restore the pair verbatim.",
      "type": "string",
      "default": ""
    },
    "cell_updates_json": {
      "description": "update: JSON array serialized as a string, e.g. [{\"cell_name\":\"name\",\"set_attributes\":{\"ishidden\":\"1\"}}]. Each item must carry set_attributes, remove_attributes (JSON array of attribute names to detach, e.g. [{\"cell_name\":\"iconRendererProvider\",\"remove_attributes\":[\"imageproviderwebresource\"]}]), or both. Patch layout cell attributes without changing FetchXML; do not combine with fetchxml. Read docs://instructions_for_views for supported attributes and icon/tooltip contracts.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `layoutxml_instructions` | `docs://instructions_for_views` | `text/markdown` | The tool description says to read docs://instructions_for_views before creating or changing views — it defines layout cell attributes, QuickFind behavior, and the icon/tooltip function contract. |

## When To Use

- Survey an entity's views before editing — `list` returns system (savedquery) or personal (userquery) views with query type, default/active/managed flags, and a name filter; a single name match jumps straight to detail.
- Inspect one view's FetchXML and LayoutXML with `detail` (returned in structured content) before touching it.
- Create a public view from FetchXML — grid columns are generated automatically in attribute order with widths by data type.
- Rebuild a view's grid from new FetchXML, or patch just layout cell attributes (hide a column, attach icon/tooltip web resources) with `cell_updates_json` without touching the query.
- Rename a view, make a public view the entity default, or roll a bad edit back with `undo` from the saved backup pair.

## Notes

- Read docs://instructions_for_views before create/update — especially for layout cell attributes and the icon/tooltip JS function contract (`rowData`, `{col}_Value`, `[imgName, tooltip]` return).
- `update` accepts either `fetchxml` (rebuilds the grid; surviving cells keep their attributes) or `cell_updates_json` (patches cells only) — never both; FetchXML is server-side validated first and a failing update is blocked before anything is written.
- Every mutating `update`/`rename` saves a pre-change backup pair (`{viewId}_{timestamp}.fetchxml.xml` + `.layoutxml.xml` under `.devkit/manage_view/{entity}/`) returned as `fetchXmlBackupPath` + `layoutXmlBackupPath`; `undo` requires BOTH files of one matching pair and restores them verbatim.
- Created views are always Public (`querytype=0`); `set_default` only accepts Public views and clears previous defaults so exactly one remains (reported as `clearedPreviousDefaults`).
- Every mutation publishes the affected entity (`published` field); name resolution is fuzzy — ambiguous `view_name` matches return candidates and ask for `view_id`.
- QuickFind views: searchable fields are the `<condition>` elements inside `<filter isquickfindfields="1">`; grid columns there are display only.
- Dry-run mode: create/update/rename/set_default/undo all return a `[DryRun]` summary (`status: "not_executed"`) without writing.

## Example

```json
{
  "action": "update",
  "entity_name": "all_project",
  "view_name": "Active Projects",
  "fetchxml": "<fetch><entity name='all_project'><attribute name='all_name'/><attribute name='statecode'/><attribute name='all_budget'/><filter><condition attribute='statecode' operator='eq' value='0'/></filter></entity></fetch>"
}
```

## Output

Success returns structured JSON (`UpsertViewResult`) with a `[Success]`-prefixed `summary` line plus `action`, `entity`, `viewId`, `viewName`, and `status`; `list`/`detail` return `views[]` (viewId, viewName, queryType, isDefault, isActive, isManaged, source) with fetchxml/layoutxml in detail, mutations add `published`, and update/rename add `fetchXmlBackupPath` + `layoutXmlBackupPath` (undo adds `restored`). Errors return `[Error]` text with a `[Hint]` (e.g. "Use manage_view action='list' to find views") and `IsError: true`; blocked validation errors include the error list in structured content; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_view` to create a public view of open projects sorted by budget."
- "Use `manage_view` to add row icons to the Active Accounts view with my JavaScript web resource."
- "Check the current FetchXML of the My Open Cases view with `manage_view` and summarize what I should do next."

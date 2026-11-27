## Summary

| Field | Value |
|---|---|
| Tool name | `manage_form` |
| MCP title | `Manage entity forms` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageFormTool.cs` |
| Estimated token count | `~1328 tokens (installed SDK tool JSON, o200k_base, measured 2026-11-27)` |
| Last verified | `2026-11-27 (installed CLI metadata)` |

## MCP Tool Description (Exact)

```text
Manage Dataverse entity forms and system dashboards (systemform). Actions: 'list', 'detail', 'navigation_list' (read-only) | 'create', 'update', 'rename', 'undo' (mutations — require System Administrator).

WHEN TO USE:
- List or inspect entity forms and system dashboards (list, detail) before editing. For system dashboards, omit entity_name and use form_type=0.
- List the Related menu of an entity form with navigation_list and form_id before changing it with manage_navigation operations
- Create a Quick Create form with action='create', form_type=7, form_name, and FormXML from the source form's detail result or a file
- Create a system dashboard with form_type=0, form_name, and formxml. Dashboard detail accepts form_id or a unique form_name match. Update and undo require form_id.
- Apply form operations via action=update (recommended: operations JSON) or raw formxml (advanced/undo)
- Bind installed PCF controls to field or subgrid instances with manage_custom_control operations. Discover names and manifest parameters with get_custom_controls.
- Rename a form, or restore a form from a .formxml backup (undo) — the result's backupPath points to the pre-change backup; pass it as formxml to action='undo' to restore

RELATED TOOLS:
- get_tables → entity logical names; manage_view → entity views; publish_customizations → batch publish
- See schema://formxml + docs://instructions_for_formxml for FormXML structure and operation examples
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update', 'rename', 'undo', 'navigation_list'. |
| `entity_name` | `string` | No | `""` | Entity display or logical name, e.g. 'Account' or 'account'. Omit for system dashboard list/detail/create/update/undo. |
| `form_id` | `string` | No | `""` | Form GUID. Required for update/rename/undo/navigation_list. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous. |
| `form_name` | `string` | No | `""` | create/rename: new form name. list/detail: name contains filter. Dashboard list returns all matches. Entity list with one name match returns detail. In detail, ignored if form_id is set. |
| `form_type` | `integer` | No | `0` | System dashboards: 0 (default) with entity_name omitted. Entity create: 7=QuickCreate. Entity list/detail: 0 or omit for all types, 2=Main, 4=Preview, 5=Mobile, 6=QuickView, 7=QuickCreate, 8=Dialog, 11=Card, 12=MainInteractive. |
| `include_formxml` | `boolean` | No | `false` | List mode only — include formxml in each entry. Detail always includes formxml. |
| `formxml` | `string` | No | `""` | Raw FormXML or a file path for create/update. Required for dashboards. For undo, use the backupPath from update. |
| `operations` | `string` | No | `""` | Entity-form update only: serialized JSON operation array. Each object uses action for the family and manage_action for its verb. See docs://instructions_for_formxml. |
| `solution_name` | `string` | No | `""` | Optional unmanaged solution unique or display name. Entity forms: create/update/rename/undo. System dashboards: create/update. |
| `env` | `string` | No | `null` | Optional .env connection group: numeric id such as "1", alias such as "prod", or "default" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update', 'rename', 'undo', 'navigation_list'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity display or logical name, e.g. 'Account' or 'account'. Omit for system dashboard list/detail/create/update/undo.",
      "type": "string",
      "default": ""
    },
    "form_id": {
      "description": "Form GUID. Required for update/rename/undo/navigation_list. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous.",
      "type": "string",
      "default": ""
    },
    "form_name": {
      "description": "create/rename: new form name. list/detail: name contains filter. Dashboard list returns all matches. Entity list with one name match returns detail. In detail, ignored if form_id is set.",
      "type": "string",
      "default": ""
    },
    "form_type": {
      "description": "System dashboards: 0 (default) with entity_name omitted. Entity create: 7=QuickCreate. Entity list/detail: 0 or omit for all types, 2=Main, 4=Preview, 5=Mobile, 6=QuickView, 7=QuickCreate, 8=Dialog, 11=Card, 12=MainInteractive.",
      "type": "integer",
      "default": 0
    },
    "include_formxml": {
      "description": "List mode only — include formxml in each entry. Detail always includes formxml.",
      "type": "boolean",
      "default": false
    },
    "formxml": {
      "description": "Raw FormXML or a file path for create/update. Required for dashboards. For undo, use the backupPath from update.",
      "type": "string",
      "default": ""
    },
    "operations": {
      "description": "Entity-form update only: serialized JSON operation array. Each object uses action for the family and manage_action for its verb. See docs://instructions_for_formxml.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Optional unmanaged solution unique or display name. Entity forms: create/update/rename/undo. System dashboards: create/update.",
      "type": "string",
      "default": ""
    },
    "env": {
      "description": "Optional .env connection group: numeric id such as \"1\", alias such as \"prod\", or \"default\" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups.",
      "type": "string",
      "default": null
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `formxml_instructions` | `docs://instructions_for_formxml` | `text/markdown` | Documents form operations, including field and subgrid PCF bindings. |
| `formxml_schema` | `schema://formxml` | `application/xml` | Modified FormXML is always validated against this XSD before saving — read schema://formxml before hand-crafting formxml so the structure passes validation. |

## When To Use

- List or inspect the forms of an entity (type, default/active/managed flags, pretty-printed formxml) before editing anything.
- Apply structured form operations — add, remove, or reorder tabs, sections, and fields — via `action='update'` with an `operations` JSON array (the recommended flow).
- Find the registered PCF name and manifest parameters with [get_custom_controls](mcp_get_custom_controls). Then use `manage_custom_control` to bind the component to an existing field or subgrid.
- Replace raw FormXML directly (`formxml` parameter, advanced) or restore a form from the `.formxml` backup returned by a previous mutation (`action='undo'`).
- Rename a form safely with a pre-change backup and automatic publish.
- Use `form_type=0` and omit `entity_name` to create a system dashboard with `form_name` and `formxml`. Use the returned `formId` for `detail`, `update`, or `undo`. See `docs://instructions_for_formxml` for an example.

## Notes

- Mutations (`create`/`update`/`rename`/`undo`) require the System Administrator role. Read-only `list` and `detail` are open to everyone.
- `update` accepts either `operations` or `formxml`, never both; the modified FormXML is always XSD-validated (no bypass) and validation errors block the change with `status: "blocked_validation"`.
- Update and rename save a JSON backup envelope and return its path as `backupPath`. Undo revalidates, restores, and publishes the FormXML.
- Dashboard create and update validate FormXML and publish by dashboard GUID. Supply `solution_name` to add the system dashboard to a solution and check `isAddToSolution` in the result.
- `update` and `rename` publish the entity automatically; when Dataverse rejects the publish the result reports `updated_publish_failed`/`renamed_publish_failed` with `published: false`.
- Name-based `detail` with multiple matches returns the candidates (`status: "ambiguous"`) — pass `form_id` to disambiguate; detail also verifies the form belongs to the requested entity.
- Dry-run is supported for `create`/`update`/`rename`/`undo` (`[DryRun]` without mutating or writing the backup).
- PCF operations use FormXML factors `0` for Phone, `1` for Tablet, and `2` for Web. Supply `replace: true` to replace a different PCF on a selected device.
- Select repeated fields using the instance's `control_id`. Subgrid bindings use the selected subgrid's table, relationship, and view. See `docs://instructions_for_formxml` for examples of both target types.

## Example

```json
{
  "action": "update",
  "entity_name": "account",
  "form_id": "3d8ad272-7c81-435c-b30f-682beb5f45eb",
  "operations": "[{\"action\":\"manage_custom_control\",\"manage_action\":\"bind\",\"field\":\"name\",\"custom_control_name\":\"contoso_Controls.TextField\",\"form_factors\":[2],\"parameters\":{\"value\":{\"field\":\"name\"}}}]"
}
```

## Output

Success returns structured JSON (`UpsertFormResult`) with `action`, `entity`, `formId`/`formName`, `formType`/`formTypeName`, `isDefault`/`isActive`/`isManaged`, `version`, `operationsCount`/`operationSummaries` for updates, `backupPath`, `published`, and `validationWarnings`; the first summary line is `[Success]`. Errors return `[Error]` with a `[Hint]` for missing or invalid `form_id`, entity mismatches, passing both `operations` and `formxml`, validation failures (`blocked_validation`), and non-admin callers.

## Prompt Examples

- "Show me how to use `manage_form` to add a new tab to the account main form."
- "Use `manage_form` to rename the custom case form and keep a backup."
- "Check which forms exist on the lead entity with `manage_form` and summarize what I should do next."
- "Find an installed dataset PCF and bind it to the Contacts subgrid on the account main form for Web."

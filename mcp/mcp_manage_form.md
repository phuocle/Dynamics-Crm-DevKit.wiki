## Summary

| Field | Value |
|---|---|
| Tool name | `manage_form` |
| MCP title | `Manage entity forms` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageFormTool.cs` |
| Estimated token count | `~936 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse entity forms and system dashboards (systemform). Actions: 'list', 'detail' (read-only) | 'create', 'update', 'rename', 'undo' (mutations — require System Administrator).

WHEN TO USE:
- List or inspect forms of an entity (list, detail) before editing
- Create a Quick Create form with action='create', form_type=7, form_name, and FormXML from the source form's detail result or a file
- Create a system dashboard with form_type=0, form_name, and formxml. For dashboard detail, update, or undo, pass form_id. Omit entity_name for dashboards.
- Apply form operations via action=update (recommended: operations JSON) or raw formxml (advanced/undo)
- Rename a form, or restore a form from a .formxml backup (undo) — the result's backupPath points to the pre-change backup; pass it as formxml to action='undo' to restore

RELATED TOOLS:
- get_tables → entity logical names; manage_view → entity views; publish_customizations → batch publish
- See schema://formxml + docs://instructions_for_formxml for FormXML structure and operation examples
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'update', 'rename', 'undo'. |
| `entity_name` | `string` | No | `""` | Entity display or logical name, e.g. 'Account' or 'account'. Omit for system dashboard create/detail/update/undo. |
| `form_id` | `string` | No | `""` | Form GUID. Required for update/rename/undo. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous. |
| `form_name` | `string` | No | `""` | New name for create/rename. Name filter for entity list/detail. |
| `form_type` | `integer` | No | `0` | Create uses 0 for a system dashboard or 7 for Quick Create. For entity list/detail, 0 includes all entity form types. |
| `include_formxml` | `boolean` | No | `false` | List mode only — include formxml in each entry. Detail always includes formxml. |
| `formxml` | `string` | No | `""` | Raw FormXML or a file path for create/update. Required for dashboards. For undo, use the backupPath from update. |
| `operations` | `string` | No | `""` | Entity-form update only. Pass a serialized JSON array of operations. |
| `solution_name` | `string` | No | `""` | Optional solution unique or display name for system dashboard create/update. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'update', 'rename', 'undo'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity display or logical name, e.g. 'Account' or 'account'. Omit for system dashboard create/detail/update/undo.",
      "type": "string",
      "default": ""
    },
    "form_id": {
      "description": "Form GUID. Required for update/rename/undo. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous.",
      "type": "string",
      "default": ""
    },
    "form_name": {
      "description": "create/rename: new form name. list/detail: name contains filter; one match returns detail. In detail, ignored if form_id is set.",
      "type": "string",
      "default": ""
    },
    "form_type": {
      "description": "create: 0=Dashboard (omit entity_name), 7=QuickCreate (requires entity_name). Entity list/detail: 0 or omit for all types, 2=Main, 4=Preview, 5=Mobile, 6=QuickView, 7=QuickCreate, 8=Dialog, 11=Card, 12=MainInteractive.",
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
      "description": "Optional solution unique or display name for system dashboard create/update.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `formxml_instructions` | `docs://instructions_for_formxml` | `text/markdown` | The tool description points to docs://instructions_for_formxml for the operations contract (`manage_tab` families with `manage_action` verbs) and FormXML edit examples. |
| `formxml_schema` | `schema://formxml` | `application/xml` | Modified FormXML is always validated against this XSD before saving — read schema://formxml before hand-crafting formxml so the structure passes validation. |

## When To Use

- List or inspect the forms of an entity (type, default/active/managed flags, pretty-printed formxml) before editing anything.
- Apply structured form operations — add, remove, or reorder tabs, sections, and fields — via `action='update'` with an `operations` JSON array (the recommended flow).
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

## Example

```json
{
  "action": "update",
  "entity_name": "account",
  "form_id": "3d8ad272-7c81-435c-b30f-682beb5f45eb",
  "operations": "[{\"action\":\"manage_tab\",\"manage_action\":\"add\",\"title\":\"DevKit Notes\"}]"
}
```

## Output

Success returns structured JSON (`UpsertFormResult`) with `action`, `entity`, `formId`/`formName`, `formType`/`formTypeName`, `isDefault`/`isActive`/`isManaged`, `version`, `operationsCount`/`operationSummaries` for updates, `backupPath`, `published`, and `validationWarnings`; the first summary line is `[Success]`. Errors return `[Error]` with a `[Hint]` for missing or invalid `form_id`, entity mismatches, passing both `operations` and `formxml`, validation failures (`blocked_validation`), and non-admin callers.

## Prompt Examples

- "Show me how to use `manage_form` to add a new tab to the account main form."
- "Use `manage_form` to rename the custom case form and keep a backup."
- "Check which forms exist on the lead entity with `manage_form` and summarize what I should do next."

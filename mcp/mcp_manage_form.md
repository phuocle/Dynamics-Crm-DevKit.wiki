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
Manage form definitions (systemform) for a Dataverse entity. Actions: 'list', 'detail' (read-only) | 'update', 'rename', 'undo' (mutations — require System Administrator).

WHEN TO USE:
- List or inspect forms of an entity (list, detail) before editing
- Apply form operations via action=update (recommended: operations JSON) or raw formxml (advanced/undo)
- Rename a form, or restore a form from a .formxml backup (undo) — the result's backupPath points to the pre-change backup; pass it as formxml to action='undo' to restore

RELATED TOOLS:
- get_tables → entity logical names; manage_view → entity views; publish_customizations → batch publish
- See schema://formxml + docs://instructions_for_formxml for FormXML structure and operation examples
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'update', 'rename', 'undo'. |
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name (Display Name is resolved first; e.g. 'Account' or 'account'). |
| `form_id` | `string` | No | `""` | Form GUID. Required for update/rename/undo. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous. |
| `form_name` | `string` | No | `""` | list/detail: name contains filter; one match returns detail. In detail, ignored if form_id is set. rename: new form name; form_id identifies the form. |
| `form_type` | `integer` | No | `0` | 2=Main, 4=Preview, 5=Mobile, 6=QuickView, 7=QuickCreate, 8=Dialog, 11=MainInteractive, 12=Card. 0 or omit = all types. |
| `include_formxml` | `boolean` | No | `false` | List mode only — include formxml in each entry. Detail always includes formxml. |
| `formxml` | `string` | No | `""` | update (advanced) / undo: raw FormXML string or backup file path (.formxml). Auto-detects. Use 'operations' for the recommended flow. |
| `operations` | `string` | No | `""` | update (recommended): string containing a JSON array of operations. Each object uses action for the operation family (e.g. manage_tab) and manage_action for its verb (e.g. add). Read docs://instructions_for_formxml for fields and examples; serialize the array once. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'update', 'rename', 'undo'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity Display Name or logical name (Display Name is resolved first; e.g. 'Account' or 'account').",
      "type": "string",
      "default": ""
    },
    "form_id": {
      "description": "Form GUID. Required for update/rename/undo. For detail, provide form_id or a form_name filter; use the GUID when name matches are ambiguous.",
      "type": "string",
      "default": ""
    },
    "form_name": {
      "description": "list/detail: name contains filter; one match returns detail. In detail, ignored if form_id is set. rename: new form name; form_id identifies the form.",
      "type": "string",
      "default": ""
    },
    "form_type": {
      "description": "2=Main, 4=Preview, 5=Mobile, 6=QuickView, 7=QuickCreate, 8=Dialog, 11=MainInteractive, 12=Card. 0 or omit = all types.",
      "type": "integer",
      "default": 0
    },
    "include_formxml": {
      "description": "List mode only — include formxml in each entry. Detail always includes formxml.",
      "type": "boolean",
      "default": false
    },
    "formxml": {
      "description": "update (advanced) / undo: raw FormXML string or backup file path (.formxml). Auto-detects. Use 'operations' for the recommended flow.",
      "type": "string",
      "default": ""
    },
    "operations": {
      "description": "update (recommended): string containing a JSON array of operations. Each object uses action for the operation family (e.g. manage_tab) and manage_action for its verb (e.g. add). Read docs://instructions_for_formxml for fields and examples; serialize the array once.",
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

## Notes

- Mutations (`update`/`rename`/`undo`) require the System Administrator role — other users are rejected early with their current roles listed; `list`/`detail` are open to everyone.
- `update` accepts either `operations` or `formxml`, never both; the modified FormXML is always XSD-validated (no bypass) and validation errors block the change with `status: "blocked_validation"`.
- Every mutation snapshots the pre-change FormXML to a `.formxml` backup and returns its path as `backupPath`; `undo` reads that file (raw XML or the JSON backup envelope), re-validates, restores, and publishes.
- `update` and `rename` publish the entity automatically; when Dataverse rejects the publish the result reports `updated_publish_failed`/`renamed_publish_failed` with `published: false`.
- Name-based `detail` with multiple matches returns the candidates (`status: "ambiguous"`) — pass `form_id` to disambiguate; detail also verifies the form belongs to the requested entity.
- Dry-run is supported for `update`/`rename`/`undo` (`[DryRun]` without mutating or writing the backup).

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

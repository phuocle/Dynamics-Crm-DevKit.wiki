## Summary

| Field | Value |
|---|---|
| Tool name | `manage_webresource` |
| MCP title | `Manage web resources` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageWebResourceTool.cs` |
| Estimated token count | `~878 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse web resources — list / detail / create / update / delete.
detail/update/delete need web_resource_id (GUID, Display Name, or unique name); create needs name + file_path + type + solution_name.
On create the prefix in name must match the solution's publisher prefix; on mismatch the tool errors with the suggested name — re-call with it. Create adds the web resource to the solution and publishes; update also publishes; delete is irreversible.
Types: js, html, css, xml, png, jpg, gif, svg, ico, resx, xsl, xap. Naming: {prefix}_/path/filename.ext (e.g. 'v4_/entities/Account.form.js').

WHEN TO USE:
- Upload/update/inspect a web resource
- Find library_name for build_form_xml add_event/add_library (run list first)
- Combine with build_form_xml + manage_form to wire JS into a form
- Creating a JS web resource for view icons/tooltips → the function contract (rowData/{col}_Value, [imgName, tooltip] return) is in docs://instructions_for_views — read it first

RELATED TOOLS:
- get_solution_components → find solution names for create
- manage_form → wire the JS library into a form
- publish_customizations → publish other components (create/update auto-publish)
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | list / detail / create / update / delete. |
| `web_resource_id` | `string` | No | `""` | GUID, Display Name, or unique name. Required: detail/update/delete. |
| `name` | `string` | No | `""` | Unique name (e.g. 'v4_/entities/Account.form.js'). Required: create. list: contains filter across Display Name and unique name. |
| `display_name` | `string` | No | `""` | Display Name. Optional: create/update. |
| `description` | `string` | No | `""` | Description. Optional: create/update. |
| `file_path` | `string` | No | `""` | Absolute or relative file path. Required: create. Tool reads file and converts to base64 internally. |
| `type` | `string` | No | `""` | Required: create. See description for values. Ignored on other actions. |
| `solution_name` | `string` | No | `""` | list: filter. create: REQUIRED — used to resolve publisher prefix and add WR to solution. |
| `type_filter` | `string` | No | `""` | list only. See type values. |
| `max_records` | `integer` | No | `50` | 1-500. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "list / detail / create / update / delete.",
      "type": "string",
      "default": ""
    },
    "web_resource_id": {
      "description": "GUID, Display Name, or unique name. Required: detail/update/delete.",
      "type": "string",
      "default": ""
    },
    "name": {
      "description": "Unique name (e.g. 'v4_/entities/Account.form.js'). Required: create. list: contains filter across Display Name and unique name.",
      "type": "string",
      "default": ""
    },
    "display_name": {
      "description": "Display Name. Optional: create/update.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Description. Optional: create/update.",
      "type": "string",
      "default": ""
    },
    "file_path": {
      "description": "Absolute or relative file path. Required: create. Tool reads file and converts to base64 internally.",
      "type": "string",
      "default": ""
    },
    "type": {
      "description": "Required: create. See description for values. Ignored on other actions.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "list: filter. create: REQUIRED — used to resolve publisher prefix and add WR to solution.",
      "type": "string",
      "default": ""
    },
    "type_filter": {
      "description": "list only. See type values.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "1-500.",
      "type": "integer",
      "default": 50
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `layoutxml_instructions` | `docs://instructions_for_views` | `text/markdown` | For JS web resources used as view icons/tooltips, the tool description points at docs://instructions_for_views — it defines the icon/tooltip function contract the script must implement. |

## When To Use

- Publish a JavaScript/CSS/HTML/image file into Dataverse as a web resource, automatically added to the chosen solution and published in the same call.
- Push a locally edited file to an existing web resource with `update` (also publishes), or adjust its display name and description.
- Inspect a web resource with `detail` — type, customization flags, dependency XML, created/modified info — before wiring it into forms or views.
- Find the exact unique `name` of a library to pass as `library_name`/`library` to form/ribbon tooling (run `list` with a name or type filter first).
- Prepare a JS web resource that implements the view icon/tooltip contract described in docs://instructions_for_views.

## Notes

- `create` requires `name`, `file_path`, `type`, and `solution_name`; the prefix before the first underscore in `name` must match the solution's publisher prefix — on mismatch the error returns the exact suggested name to re-call with (e.g. `PrefixMismatch: ... re-call with name='all_/...'`).
- Duplicate guard: if `name` or `display_name` already resolves to an existing web resource, create errors and tells you to use `update` instead.
- `update`/`delete` refuse managed-and-not-customizable web resources; `delete` is irreversible (no backup is taken).
- `create` and `update` publish automatically (`published` in the result); use `publish_customizations` only for other components.
- `list` shows unmanaged web resources only, filtered by name contains, `type_filter`, and `solution_name`, with `max_records` clamped to 1-500.
- `web_resource_id` resolves GUID first, then Display Name, then unique name; ambiguous matches return candidates with a hint.
- Dry-run mode: create/update/delete return a `[DryRun]` summary (`status: "not_executed"`) without touching Dataverse.

## Example

```json
{
  "action": "create",
  "name": "all_/entities/Account.form.js",
  "file_path": "src/js/Account.form.js",
  "type": "js",
  "solution_name": "all_in_one",
  "display_name": "Account Form Script"
}
```

## Output

Success returns structured JSON (`ManageWebResourceResult`) with a `[Success]`-prefixed `summary` line plus `action` and a `webResources[]` array (webResourceId, name, displayName, type, typeCode, isManaged); create/update add `solutionName`, `isAddToSolution`/`addToSolutionMethod` (and `addToSolutionWarning` if the solution add failed), and `published`. Errors return `[Error]` text with a `[Hint]` (e.g. "Use manage_webresource(action='list') to discover web resources" or the suggested prefixed name) and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_webresource` to deploy an updated form script file to my dev environment."
- "Use `manage_webresource` to create the icon PNG for my custom entity in the all_in_one solution."
- "Check whether the Account.form.js web resource already exists with `manage_webresource` and summarize what I should do next."

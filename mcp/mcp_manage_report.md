## Summary

| Field | Value |
|---|---|
| Tool name | `manage_report` |
| MCP title | `Manage SSRS reports` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageReportTool.cs` |
| Estimated token count | `~1094 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse SSRS reports and local RDL files: list/detail/download read Dataverse; update writes an existing unmanaged report. create, add_dataset and update_dataset operate locally only. New reports are deployed via VSIX/CLI; update needs no publish.

Before RDL or dataset work, read docs://instructions_for_manage_report for local paths, backups, FetchXML support, language selection and deployment behavior. Dataset actions require file_path, dataset_name and fetchxml; a system view name also requires entity_name.

Use get_solution_components to find solutions and execute_fetchxml to query report records.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'detail', 'create', 'download', 'update', 'add_dataset', 'update_dataset'. |
| `report_id` | `string` | No | `""` | Report identifier: GUID, report name, or .rdl file name. Required for detail/download/update. |
| `file_path` | `string` | No | `""` | create/update: local .rdl file path. Relative paths resolve against the workspace folder (auto-resolved from MCP roots or server cwd). create: content source for the new local file — omit to use the embedded ReportTemplate.rdl. |
| `name` | `string` | No | `""` | create: report name, also used for the new local file name. Default: file_path file name without extension, or 'Report Template' when using the embedded template. |
| `description` | `string` | No | `""` | update: report description. |
| `language` | `string` | No | `""` | update: language name (e.g. 'English') or LCID selecting which language copy of a same-named report to update. Ignored when report_id is a GUID. Default: organization's base language. |
| `solution_name` | `string` | No | `""` | list: filter reports by solution unique or display name. |
| `name_filter` | `string` | No | `""` | list: case-insensitive contains filter on report name or file name. |
| `max_records` | `integer` | No | `50` | list: max records, 1-500. Default 50. |
| `dataset_name` | `string` | No | `""` | add_dataset/update_dataset: dataset name to create or update. Required for dataset actions. |
| `fetchxml` | `string` | No | `""` | add_dataset/update_dataset: FetchXML or a system view name. A view name also requires entity_name. Required for add_dataset/update_dataset. |
| `entity_name` | `string` | No | `""` | add_dataset/update_dataset: entity display/logical name required when fetchxml is a system view name; optional for direct FetchXML and validated when supplied. |
| `output_folder` | `string` | No | `""` | create/download: local folder to save the .rdl into instead of the default folder (.devkit/manage_report/ for create, .devkit/manage_report/downloads/{languageCode}/ for download). Relative paths resolve against the workspace folder. If the folder contains exactly one .rptproj, the saved .rdl is added to it as a Report item when missing. |
| `prefilter` | `boolean` | No | `true` | add_dataset/update_dataset: enable the VSIX-style pre-filter for the root entity. Linked entities are never pre-filtered. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'detail', 'create', 'download', 'update', 'add_dataset', 'update_dataset'.",
      "type": "string",
      "default": ""
    },
    "report_id": {
      "description": "Report identifier: GUID, report name, or .rdl file name. Required for detail/download/update.",
      "type": "string",
      "default": ""
    },
    "file_path": {
      "description": "create/update: local .rdl file path. Relative paths resolve against the workspace folder (auto-resolved from MCP roots or server cwd). create: content source for the new local file — omit to use the embedded ReportTemplate.rdl.",
      "type": "string",
      "default": ""
    },
    "name": {
      "description": "create: report name, also used for the new local file name. Default: file_path file name without extension, or 'Report Template' when using the embedded template.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "update: report description.",
      "type": "string",
      "default": ""
    },
    "language": {
      "description": "update: language name (e.g. 'English') or LCID selecting which language copy of a same-named report to update. Ignored when report_id is a GUID. Default: organization's base language.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "list: filter reports by solution unique or display name.",
      "type": "string",
      "default": ""
    },
    "name_filter": {
      "description": "list: case-insensitive contains filter on report name or file name.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "list: max records, 1-500. Default 50.",
      "type": "integer",
      "default": 50
    },
    "dataset_name": {
      "description": "add_dataset/update_dataset: dataset name to create or update. Required for dataset actions.",
      "type": "string",
      "default": ""
    },
    "fetchxml": {
      "description": "add_dataset/update_dataset: FetchXML or a system view name. A view name also requires entity_name. Required for add_dataset/update_dataset.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "add_dataset/update_dataset: entity display/logical name required when fetchxml is a system view name; optional for direct FetchXML and validated when supplied.",
      "type": "string",
      "default": ""
    },
    "output_folder": {
      "description": "create/download: local folder to save the .rdl into instead of the default folder (.devkit/manage_report/ for create, .devkit/manage_report/downloads/{languageCode}/ for download). Relative paths resolve against the workspace folder. If the folder contains exactly one .rptproj, the saved .rdl is added to it as a Report item when missing.",
      "type": "string",
      "default": ""
    },
    "prefilter": {
      "description": "add_dataset/update_dataset: enable the VSIX-style pre-filter for the root entity. Linked entities are never pre-filtered.",
      "type": "boolean",
      "default": true
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `instructions_for_manage_report` | `docs://instructions_for_manage_report` | `text/markdown` | The tool description says to read docs://instructions_for_manage_report before RDL or dataset work — it covers local paths, backups, FetchXML support, language selection, and deployment behavior. |

## When To Use

- Survey existing SSRS reports with `list` (filter by name/file name or by solution membership), then pull one report's metadata with `detail` — data sources, data sets, language, customization flags.
- Download a report's RDL body from Dataverse to local disk so you can edit it in SSRS Designer or hand it to the VSIX/CLI deployment flow.
- Generate a fresh local .rdl from the embedded template (pre-wired with the connected org's URL, unique name, and base language) as a starting point for a new report.
- Add or refresh a FetchXML dataset inside a local .rdl — the tool builds the DataSet/Fields XML from the FetchXML projection and injects VSIX-style pre-filtering.
- Push an edited .rdl back to an existing unmanaged report with `update`, including description changes.

## Notes

- `create`, `add_dataset`, and `update_dataset` operate locally only — they never write to Dataverse; new reports reach the org via the VSIX report dialog or the CLI, and `update` needs no publish.
- `update` refuses managed-and-not-customizable reports and skips the write when the bodytext is identical ("up-to-date"); it also re-syncs `report.defaultfilter` from the RDL because Dataverse does not refresh it on bodytext updates.
- Dataset actions require the RDL to have a `Dynamics365` data source, validate the FetchXML with a top-1 probe against the server, and save a pre-change backup of the .rdl (returned as `backupPath`).
- Pre-filtering applies to the root entity only (`prefilter=true` writes `enableprefiltering` + a hidden CRM_Filtered* parameter); link-entity pre-filter attributes are stripped.
- `update` selects a language copy when a report name exists in several languages — pass `language` (name or LCID); it is ignored when `report_id` is a GUID, and the language must be provisioned in the org.
- `create` refuses to overwrite an existing local file; `output_folder` containing exactly one .rptproj gets the saved .rdl registered as a Report item.
- Dry-run mode: `create`, `download`, and `update` return `[DryRun]` summaries with `status: "not_executed"` (no file written, no Dataverse change).
- `list` enforces `max_records` 1-500 (an out-of-range value is an error, not a clamp).

## Example

```json
{
  "action": "add_dataset",
  "file_path": "Reports/AccountOverview.rdl",
  "dataset_name": "AccountSummary",
  "fetchxml": "<fetch><entity name='account'><attribute name='name'/><attribute name='revenue'/></entity></fetch>",
  "entity_name": "account"
}
```

## Output

Success returns structured JSON (`ManageReportResult`) with a `[Success]`-prefixed `summary` line plus `action`, `totalCount`, and a `reports[]` array (reportId, name, fileName, language, isManaged, bodyTextSize, dataSources/dataSets for detail); file-producing actions add `savedPath` and `sha256`, dataset actions add `datasetName`, `fieldNames`, and `backupPath`, and create adds `createMode` plus optional `rptprojPath`/`rptprojStatus`. Errors return `[Error]` text with a `[Hint]` (e.g. "Use action='list' to find report IDs") and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_report` to add a FetchXML dataset with pre-filtering to a local report definition."
- "Use `manage_report` to download the ContactTest report so I can edit it in SSRS Designer."
- "Check which reports the all_in_one solution contains with `manage_report` and summarize what I should do next."

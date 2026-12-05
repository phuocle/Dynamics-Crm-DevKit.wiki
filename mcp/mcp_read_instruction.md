## Summary

| Field | Value |
|---|---|
| Tool name | `read_instruction` |
| MCP title | Read specific instruction section(s) |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ReadInstructionTool.cs` |
| Estimated token count | ~352 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

## MCP Tool Description (Exact)

```text
Read one or more exact H2 sections from a docs:// instruction guide listed in a tool description. Both name and section are required. Separate multiple section keys with space, comma, or semicolon. No full-guide, catalog, or TOC mode; read schema:// XML schemas via resources/read.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `name` | `string` | Yes | - | Guide URI or name listed in a tool description, e.g. 'docs://data_operations_guide' or 'data_operations_guide'. Required. |
| `section` | `string` | Yes | - | One or more exact snake_case section keys listed in a tool description (separated by space, comma, or semicolon), e.g. 'bulk_upsert' or 'table, column'. Reserved values (all, null, default, toc) are rejected. Required. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "name": {
      "description": "Guide URI or name listed in a tool description, e.g. 'docs://data_operations_guide' or 'data_operations_guide'. Required.",
      "type": "string"
    },
    "section": {
      "description": "One or more exact snake_case section keys listed in a tool description (separated by space, comma, or semicolon), e.g. 'bulk_upsert' or 'table, column'. Reserved values (all, null, default, toc) are rejected. Required.",
      "type": "string"
    }
  },
  "required": [
    "name",
    "section"
  ]
}
```

## Related MCP Resources

This tool does not require any MCP resources.

## When To Use

Read the exact instruction guide sections that a tool's description lists for an action, such as payload fields, operation formats, or validation rules, before calling that tool.

## Notes

- Both `name` and `section` are required. There is no catalog, table-of-contents, or full-guide read.
- Each tool description ends with an index in the form `- docs://<guide> | sections: <keys>`. Pass the guide as `name` and one index entry as `section`. An entry may carry a label, for example `autonumber=column_autonumber`; the part after `=` is the section key.
- Separate several section keys with a space, comma, or semicolon inside one `section` string. Sections return in the requested order without duplicates.
- `name` accepts the `docs://` URI or the bare guide name, in any casing, with or without a trailing slash.
- Section keys are exact lowercase snake_case values. Reserved words (`all`, `null`, `default`, `toc`), keyword fragments, and heading text return `invalid_section_key`.
- The call is all-or-nothing: one unknown key returns `section_not_found`, and no content from the other keys is returned.
- `schema://formxml`, `schema://layoutxml`, `schema://fetchxml`, and `schema://sitemapxml` are MCP resources, not guides. Passing one returns `schema_use_resource`; read them with `resources/read`. An unknown `schema://` URI returns `schema_not_found`.
- A non-string JSON value for either parameter returns `invalid_argument_type` instead of a generic binding error.
- Errors use the `[Error]`/`[Hint]`/`[Detail]` format, and the detail JSON carries the `code`.

## Example

```json
{
  "name": "docs://schema_tools_guide",
  "section": "column_autonumber"
}
```

```json
{
  "name": "docs://data_operations_guide",
  "section": "bulk_upsert, bulk_delete; bulk_delete_job"
}
```

## Output

Returns the requested sections joined by blank lines. The text block reports the guide, the returned section keys, and the line counts. The structured content carries the guide in `name` and `uri`, the section keys in `matchedSections`, the Markdown in `content`, and the text line in `summary`.

## Prompt Examples

- "Read the autonumber rules from the schema guide."
- "Show me the form update operation contract."
- "Load the bulk upsert, bulk delete, and delete job sections of the data operations guide."

## Summary

| Field | Value |
|---|---|
| Tool name | `read_instruction` |
| MCP title | `Read specific instruction section(s)` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ReadInstructionTool.cs` |
| Estimated token count | `~333 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Read one or more exact H2 sections from a docs:// instruction guide listed in a tool description. Both name and section are required. Max 4 sections after deduplication. For multiple sections only, the combined limit is 16 KiB (16,384 UTF-8 bytes). No full-guide, catalog, or TOC mode; read schema:// XML schemas via resources/read.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `name` | `string` | Yes | - | Guide URI or name listed in a tool description, e.g. 'docs://data_operations_guide' or 'data_operations_guide'. Required. |
| `section` | `string` | Yes | - | Required. Exact snake_case keys separated by space, comma, or semicolon. Example: read_instruction(name='schema_tools_guide', section='dependencies, component_layers'). Reserved: all, null, default, toc. |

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
      "description": "Required. Exact snake_case keys separated by space, comma, or semicolon. Example: read_instruction(name='schema_tools_guide', section='dependencies, component_layers'). Reserved: all, null, default, toc.",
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

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `formxml_schema` | `schema://formxml` | `application/xml` | Listed in full MCP resource catalog (`read_instruction` reads embedded `docs://` sections; use MCP `resources/read` for `schema://` resources). |
| `layoutxml_schema` | `schema://layoutxml` | `application/xml` | Listed in full MCP resource catalog (`read_instruction` reads embedded `docs://` sections; use MCP `resources/read` for `schema://` resources). |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Listed in full MCP resource catalog (`read_instruction` reads embedded `docs://` sections; use MCP `resources/read` for `schema://` resources). |
| `dialogxml_schema` | `schema://dialogxml` | `application/xml` | Listed in full MCP resource catalog (`read_instruction` reads embedded `docs://` sections; use MCP `resources/read` for `schema://` resources). |

## When To Use

- Read one or more exact H2 sections from an embedded `docs://` instruction guide listed in a consolidated tool's description before building a complex payload.
- Fetch multiple related sections in a single call by separating snake_case section keys with spaces, commas, or semicolons (for example `section: "table, column"`).

## Notes

- Both `name` and `section` are required JSON strings. Full-guide, catalog, and TOC reads are NOT supported; reserved section keys (`all`, `null`, `default`, `toc`) and non-snake_case keys are rejected.
- Validation is all-or-nothing: if any requested section key is invalid or missing, an `[Error]` is returned with no partial content.
- The 12 embedded `docs://` guides are intentionally NOT exposed as MCP `resources/list` entries so clients read only the exact section(s) needed: `data_operations_guide`, `instructions_for_sql`, `instructions_for_manage_ribbon`, `instructions_for_manage_command`, `instructions_for_manage_report`, `instructions_for_manage_webresource`, `instructions_for_manage_admin`, `instructions_for_manage_app`, `instructions_for_formxml`, `instructions_for_views`, `schema_tools_guide`, and `server_logic_guide`.
- XML schemas (`schema://fetchxml`, `schema://formxml`, `schema://layoutxml`, `schema://sitemapxml`) are MCP resources and must be read via MCP `resources/read` — passing a `schema://` URI to `read_instruction` returns a `schema_use_resource` error pointing to `resources/read`.
- Runs completely offline with no Dataverse connection and no `env` parameter.

## Example

```json
{
  "name": "docs://schema_tools_guide",
  "section": "column_autonumber"
}
```

## Output

Returns a structured `ReadInstructionResult` (`kind: "instruction"`, `mode: "section"`, `name`, `title`, `uri`, `lines`, `totalLines`, `matchedSections`, `content`) with a `[Success]` summary reporting how many sections and lines were returned.

## Prompt Examples

- "Use `read_instruction` to read the `column_autonumber` section of `docs://schema_tools_guide` before creating an autonumber column."
- "Fetch the `operation_contract` and `manage_fields` sections of `docs://instructions_for_formxml` with `read_instruction`."
- "Read the `bulk_upsert` section of `docs://data_operations_guide` using `read_instruction` and summarize the CSV/JSON format requirements."

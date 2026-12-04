## Summary

| Field | Value |
|---|---|
| Tool name | `read_instruction` |
| MCP title | Read instruction and schema resource content |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ReadInstructionTool.cs` |
| Estimated token count | ~507 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Fetch docs:// instructions and schema:// XML schemas referenced by tool descriptions.
- name empty → catalog of all instructions/schemas.
- Guides < 20 KB return full content; large guides (>= 20 KB) return a TOC when section is omitted — pass section='kw1,kw2' (e.g. 'subgrid,specialized' or 'key'), 'toc', or 'all'.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `name` | `string` | No | `null` | Resource name or URI (e.g. 'instructions_for_views', 'docs://schema_tools_guide', 'schema://fetchxml'). Empty = catalog. |
| `section` | `string` | No | `null` | Optional section filter: comma-separated keyword(s), 'toc', or 'all'. Omit on large guides (>=20 KB) for TOC. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "name": {
      "description": "Resource name or URI (e.g. 'instructions_for_views', 'docs://schema_tools_guide', 'schema://fetchxml'). Empty = catalog.",
      "type": "string",
      "default": null
    },
    "section": {
      "description": "Optional section filter: comma-separated keyword(s), 'toc', or 'all'. Omit on large guides (>=20 KB) for TOC.",
      "type": "string",
      "default": null
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | Referenced by tool metadata. Rules, type matrices, and immutable property lists for schema tools. Read before complex table, column, or relationship changes and when resolving schema errors. |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Referenced by tool metadata. Returns the XML schema defining the FetchXML query language. Structure: fetch > entity > attribute, filter, link-entity, order. Note: The query_data(mode='fetchxml') tool description and docs://data_operations_guide provide a curated guide. This schema is for advanced/edge cases. |

## When To Use

Discover the instruction and schema resources and read the guidance needed for an action.

## Notes

- Call without arguments for the catalog. Markdown guides at or above 20,000 UTF-8 bytes return a table of contents by default. Use section with keywords, toc or all. XML schemas return their content.

## Example

```json
{}
```

```json
{
  "name": "docs://instructions_for_formxml",
  "section": "subgrid,pcf"
}
```

```json
{
  "name": "schema://fetchxml"
}
```

## Output

Returns the catalog or structured resource content. Resource responses identify the URI and mode, and may include sections and line counts.

## Prompt Examples

- "List the available instructions and schema resources."
- "Read instructions for PCF controls on form subgrids."
- "Load the FetchXML schema reference."

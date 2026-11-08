## Summary

| Field | Value |
|---|---|
| Tool name | `read_instruction` |
| MCP title | `Read instruction and schema resource content` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ReadInstructionTool.cs` |
| Estimated token count | `~485 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Fetch the markdown/XML content behind the docs:// and schema:// resources referenced by tool descriptions. Use this when your client cannot read MCP resources (resources/read unsupported) — it returns the same content as tool output.

name empty → returns the catalog of all instructions and schemas with the tools that reference them; name set → returns the full content of that one resource. Accepts a bare resource name ('instructions_for_manage_ribbon') or a full URI ('docs://instructions_for_manage_ribbon', 'schema://fetchxml'); case-insensitive.

WHEN TO USE:
- A tool description says 'Read docs://X' but your client has no resource reader
- Check which instructions/schemas exist before a complex operation
- Re-read a guide on demand (FetchXML syntax, FormXML rules, schema tool contracts, server-logic modes)

RELATED TOOLS:
- get_tables → entity/attribute metadata (live data, not instructions)
- every tool whose description references docs:// — see the catalog returned when name is empty
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `name` | `string` | No | `""` | Resource name or URI: 'instructions_for_manage_ribbon', 'docs://instructions_for_views', 'schema://fetchxml'. Empty = return the catalog of all instructions and schemas. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "name": {
      "description": "Resource name or URI: 'instructions_for_manage_ribbon', 'docs://instructions_for_views', 'schema://fetchxml'. Empty = return the catalog of all instructions and schemas.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

This tool is the resource reader itself: with `name` empty it returns the catalog of all 13 resources below, and with a name or URI it returns that resource's full content.

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `layoutxml_instructions` | `docs://instructions_for_views` | `text/markdown` | Readable via this tool; listed in its catalog |
| `instructions_for_manage_report` | `docs://instructions_for_manage_report` | `text/markdown` | Readable via this tool; listed in its catalog |
| `sitemapxml_schema` | `schema://sitemapxml` | `text/markdown` | Readable via this tool; listed in its catalog |
| `layoutxml_schema` | `schema://layoutxml` | `application/xml` | Readable via this tool; listed in its catalog |
| `instructions_for_manage_app` | `docs://instructions_for_manage_app` | `text/markdown` | Readable via this tool; listed in its catalog |
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | Readable via this tool; listed in its catalog |
| `instructions_for_sql` | `docs://instructions_for_sql` | `text/markdown` | Readable via this tool; listed in its catalog |
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | Readable via this tool; listed in its catalog |
| `server_logic_guide` | `docs://server_logic_guide` | `text/markdown` | Readable via this tool; listed in its catalog |
| `instructions_for_manage_ribbon` | `docs://instructions_for_manage_ribbon` | `text/markdown` | Readable via this tool; listed in its catalog |
| `fetchxml_schema` | `schema://fetchxml` | `application/xml` | Readable via this tool; listed in its catalog |
| `formxml_instructions` | `docs://instructions_for_formxml` | `text/markdown` | Readable via this tool; listed in its catalog |
| `formxml_schema` | `schema://formxml` | `application/xml` | Readable via this tool; listed in its catalog |

## When To Use

- Fetch the full content of a `docs://` or `schema://` resource when a tool description says "read docs://X" but your client cannot read MCP resources (`resources/read` unsupported).
- Discover which instruction guides and XML schemas exist (call with `name` empty to get the catalog) before starting a complex operation.
- Re-read a specific guide on demand — FetchXML syntax, FormXML rules, schema tool contracts, server-logic modes, ribbon or report workflows.
- Check which tools reference a resource: both the catalog and detail results include a `referencedBy` list.

## Notes

- `name` empty returns the catalog of all 13 resources (9 `docs://` instructions, 4 `schema://` schemas) with title, URI, and referencing tools; `name` set returns the full content of that one resource.
- Input is flexible: a bare resource name (`instructions_for_manage_ribbon`), a full URI (`docs://instructions_for_views`, `schema://fetchxml`), with or without the scheme, and case-insensitive (a trailing slash is trimmed).
- Unknown names return an `[Error]` with a `[Hint]` listing all 13 valid names and URIs — call with no `name` to see the same catalog in structured form.
- Detail output carries `kind` (instruction/schema), `name`, `title`, `uri`, `referencedBy`, `lines`, and `content` — the exact content the matching MCP resource serves; `referencedBy` is discovered by scanning tool descriptions, never hand-maintained, so tool output and resource content cannot drift.
- There is no paging: large resources (e.g. the 539-line FetchXML XSD) are returned whole. Read-only with no Dataverse dependency — the catalog and content are embedded in the server.

## Example

```json
{
  "name": "docs://server_logic_guide"
}
```

## Output

- Empty `name` returns `kind=catalog` with `instructions[]` and `schemas[]` arrays (`name`, `title`, `uri`, `referencedBy`) and a summary like `[Success] 9 instruction(s) (docs://) and 4 schema(s) (schema://) available. Pass a resource name or URI ...`.
- A `name` returns `kind=instruction` or `kind=schema` with `name`, `title`, `uri`, `referencedBy`, `lines`, and the full `content`; the summary reports the resource and line count, e.g. `[Success] fetchxml_schema (schema://fetchxml) — 539 line(s), referenced by: execute_fetchxml.`
- Unknown names return `IsError=true` with `[Error]`/`[Hint]` listing every valid name and URI.

## Prompt Examples

- "Show me how to use `read_instruction` to read the server-logic guide before inspecting plugins."
- "Use `read_instruction` to list every instruction and schema resource available in this MCP server."
- "Check the schema tool contracts with `read_instruction` and summarize what I should do next."

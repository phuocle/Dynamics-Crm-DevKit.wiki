## Summary

| Field | Value |
|---|---|
| Tool name | `parse_record_url` |
| MCP title | `Parse a Dynamics 365 URL to entity and record ID` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ParseRecordUrlTool.cs` |
| Estimated token count | `~264 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Parse a Dataverse/Power Platform URL or raw GUID into record and environment identifiers.

WHEN TO USE:
- Call first when the user pastes a model-driven app, Web API, maker, admin, or legacy URL
- Extract a GUID while preserving its URL context

RELATED TOOLS:
- manage_record → read or change a parsed record
- get_tables → resolve or verify an unknown entity logical name
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `input` | `string` | No | `""` | URL, GUID, or text. URL-decoded automatically; first matching parser wins. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "input": {
      "description": "URL, GUID, or text. URL-decoded automatically; first matching parser wins.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Decode a pasted model-driven app (`main.aspx`), Web API, maker portal, admin, or legacy URL into an entity logical name and record GUID before calling `manage_record`.
- Extract the GUID from a URL while keeping its context — `etn`/`etc`/`id` handling, `viewid` from entitylist URLs, maker flow runs and solutions, legacy dialog/workflow/report/solution editors.
- Identify the environment (and flow) from maker or admin portal URLs so follow-up work targets the right environment.
- Turn a bare GUID into a starting point when nothing else about the record is known.

## Notes

- Parsers run in priority order and the first match wins: `main.aspx` → Web API → maker portal (flow run > flow > solution > admin) → legacy (`rundialog.aspx`, `workflow/edit.aspx`, `crmreports/viewer`, `solution/edit.aspx`) → raw GUID.
- Input is URL-decoded automatically (encoded braces in `viewid` work); `main.aspx` `etc=` values are resolved to logical names via org metadata (source marked `etc+id, resolved` or `unresolved`); `appid` is ignored.
- Web API URLs keep the entity set name in `entitySetName`; when it cannot be resolved, `entityName` stays null (never borrowed) and a `tip` suggests `get_tables` — this is a success, not an error.
- Maker solution URLs with a unique-name id keep it verbatim in `recordId` and the source marks it as not a record GUID; maker flow/admin URLs must contain real GUIDs — malformed ids are rejected rather than returned as garbage identifiers.
- A bare GUID succeeds with `entityName` `(unknown)` and a tip; no GUID anywhere returns `[Error] No GUID found in input.` with a hint listing the accepted URL types. Read-only, no Dataverse writes — but `etc=`/entity-set resolution does query org metadata.

## Example

```json
{
  "input": "https://dynamics-crm-devkit-v4.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=account&id=72f939f8-4e40-f111-bec6-70a8a59a451e"
}
```

## Output

- Success returns structured JSON (`ParsedRecordUrlResult`) with `entityName`, `recordId`, `source` (which parser matched), and optional `entitySetName`, `environmentId`, `flowId`, `tip`; the summary is one line, e.g. `[Success] account 72f939f8-4e40-f111-bec6-70a8a59a451e (main.aspx (etn+id)).`
- Errors return `IsError=true` with `[Error]`/`[Hint]`: empty input, or `No GUID found in input.` when every parser falls through.

## Prompt Examples

- "Show me how to use `parse_record_url` to decode a record link a user pasted into a support ticket."
- "Use `parse_record_url` to extract the record GUID and entity from this Web API URL."
- "Check this maker portal flow-run URL with `parse_record_url` and summarize what I should do next."

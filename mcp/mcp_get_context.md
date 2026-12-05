## Summary

| Field | Value |
|---|---|
| Tool name | `get_context` |
| MCP title | Inspect connection identity, .env groups, or parse Dataverse URL |
| Category | readonly |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetContextTool.cs` |
| Estimated token count | ~354 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

## MCP Tool Description (Exact)

```text
Inspect the active Dataverse identity/runtime, list configured .env connection groups offline, or parse a Dynamics 365/Power Platform URL or GUID.

ACTIONS:
- 'whoami' (default): verify live user, org, direct roles, dry-run policy, and DevKit process version/build/SHA
- 'connections': list .env connection groups, aliases, startup selection, and per-group policy without connecting
- 'parse_url': parse a main.aspx, Web API, maker/admin portal, or legacy URL (or raw GUID) into entity + recordId
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `"whoami"` | 'whoami' (default), 'connections' (offline), or 'parse_url'. |
| `input` | `string \| null` | No | `null` | Required for action='parse_url': Dynamics 365 URL, Web API URL, maker portal URL, or raw GUID. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'whoami' (default), 'connections' (offline), or 'parse_url'.",
      "type": "string",
      "default": "whoami",
      "enum": [
        "whoami",
        "connections",
        "parse_url"
      ]
    },
    "input": {
      "description": "Required for action='parse_url': Dynamics 365 URL, Web API URL, maker portal URL, or raw GUID.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "env": {
      "description": "Optional .env connection group: numeric id (\"1\"), alias (\"prod\"), or \"default\". Omit for startup connection. Call get_context(action='connections') to list groups.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    }
  }
}
```

## Related MCP Resources

This tool does not require any MCP resources.

## When To Use

Verify identity and routing before inspecting or changing Dataverse.

## Notes

- whoami uses the selected connection. Use connections without env to list the configured groups without opening the other connections. parse_url accepts the URL or GUID in input and uses the selected connection.

## Example

```json
{
  "action": "connections"
}
```

```json
{
  "action": "whoami",
  "env": "uat"
}
```

```json
{
  "action": "parse_url",
  "input": "https://org.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=account&id=11111111-1111-1111-1111-111111111111"
}
```

## Output

WhoAmI returns identity, organization, roles, environment and runtime details. Connection listing includes group IDs, aliases, startup selection and dry-run policy. URL parsing returns entityName, recordId and source when available.

## Prompt Examples

- "List the configured connection groups."
- "Verify the user and organization for UAT."
- "Extract the record ID and table from this model-driven app URL."

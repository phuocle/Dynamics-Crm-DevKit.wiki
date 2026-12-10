## Summary

| Field | Value |
|---|---|
| Tool name | `get_context` |
| MCP title | `Inspect connection identity, .env groups, or parse Dataverse URL` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GetContextTool.cs` |
| Estimated token count | `~334 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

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
| `input` | `string, null` | No | `null` | Required for action='parse_url': Dynamics 365 URL, Web API URL, maker portal URL, or raw GUID. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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

```text
This tool does not require any MCP resources.
```

## When To Use

- Verify the active Dataverse user, organization, environment URL, Dataverse version, direct security roles, dry-run policy, and DevKit CLI build/SHA with `action: "whoami"`.
- List all configured `.env` connection groups, aliases, startup selection, and per-group policy offline without connecting to Dataverse using `action: "connections"`.
- Parse any Dynamics 365 `main.aspx`, Web API, maker/admin portal, or legacy record URL (or raw GUID) into entity logical name and record GUID with `action: "parse_url"`.

## Notes

- Read-only and idempotent across all three actions (`whoami`, `connections`, `parse_url`).
- `action: "connections"` runs completely offline and rejects the `env` parameter; use it first in multi-environment setups to discover valid group IDs and aliases.
- `action: "whoami"` and `action: "parse_url"` accept `env` to target a specific `.env` group ID, alias, or `default`.
- Replaces the former standalone tools `whoami`, `connection_list`, and `parse_record_url`.

## Example

```json
{
  "action": "whoami"
}
```

## Output

Returns a structured JSON object matching the selected action: `whoami` returns user, organization, URL, version, direct roles, dry-run/impersonation state, routing `env`, and DevKit version/build/SHA; `connections` returns configured `.env` groups with IDs, aliases, startup flag, and dry-run policy; `parse_url` returns parsed entity logical name, entity type code/set, record GUID, and URL metadata.

## Prompt Examples

- "Use `get_context` with `action='connections'` to list all configured Dataverse environments and check which ones have dry-run enabled."
- "Verify which organization, user, and security roles are active in my `uat` environment with `get_context`."
- "Parse this Dynamics 365 record URL with `get_context` (`action='parse_url'`) and tell me the entity logical name and record ID."

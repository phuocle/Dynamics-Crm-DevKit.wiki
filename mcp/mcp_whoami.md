## Summary

| Field | Value |
|---|---|
| Tool name | `whoami` |
| MCP title | `Get current user and environment info` |
| Category | `readonly` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/WhoAmITool.cs` |
| Estimated token count | `~481 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Return the connected Dataverse identity, organization, direct roles, and DevKit runtime evidence.

WHEN TO USE:
- Verify the active environment and user before reading or changing data
- Verify MCP process version, build timestamp, assembly path, and SHA after reinstall

RELATED TOOLS:
- execute_fetchxml → query records with the returned userId
- manage_role → inspect role definitions and assignments
```

## Parameters

This tool has no input parameters.

## Input Schema

```json
{
  "type": "object",
  "properties": {}
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Verify which environment and user the MCP connection is using before reading or changing any data.
- Confirm your direct security roles to explain access-denied errors or missing tables.
- Check the DevKit runtime block (version, build, process start time, assembly path, SHA-256) after reinstalling the CLI to make sure a fresh MCP process is running.
- Pick up environment facts (language, base currency, audit enabled) that shape follow-up work.

## Notes

- No parameters and a single success path — call it as the first tool in a session to anchor identity and environment.
- Returns user identity (`userId`, `fullName`, `domainName`, `email`), organization details (`environmentUrl`, `version`, `orgFriendlyName`/`orgUniqueName`, `tenantId`, `environmentId`, `language`, `currency`, `fiscalStart`, `auditEnabled`), and direct `roles[]` via systemuserroles (team-inherited roles are not included — use `manage_role` action='user' for the effective list).
- `devkit` carries runtime evidence: `version`, `build`, `assemblyVersion`/`fileVersion`/`informationalVersion`, `processId`, `processStartTime`, `assemblyPath`, `assemblySha256` — compare against the manifest under `Published/<version>/` after a reinstall, then restart the MCP connector so a fresh process starts.
- Empty lists (`roles`, `warnings`) are omitted rather than serialized as `[]`; when the session impersonates another user, `impersonatedUser` is added from session policy (never from AI input).
- No OAuth token or secret appears anywhere in the output; connection failures surface as `[Error]` text via the friendly exception handler.

## Example

```json
{}
```

## Output

- Success returns structured JSON (`WhoAmIResult`) with the identity, organization, `roles[]`, and `devkit` runtime block described above, plus a one-line summary prefixed `[Success]`, e.g. `[Success] Connected to 🟢DEVKITV4 (https://dynamics-crm-devkit-v4.crm.dynamics.com) as # DEVKIT. Dataverse 9.2.26083.137. 1 security role(s).`
- Connection failures return `IsError=true` with `[Error]`/`[Hint]` text from the friendly exception handler (stripped stack trace, rewritten Dataverse fault messages).

## Prompt Examples

- "Show me how to use `whoami` to confirm which environment the MCP server is connected to."
- "Use `whoami` to verify the runtime version and assembly SHA after a devkit reinstall."
- "Check my direct security roles with `whoami` and summarize what I should do next."

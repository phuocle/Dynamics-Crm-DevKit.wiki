## Summary

| Field | Value |
|---|---|
| Tool name | `publish_customizations` |
| MCP title | `Publish customizations to make changes visible` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/PublishCustomizationsTool.cs` |
| Estimated token count | `~541 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Publish Dataverse customizations. Pass at least one target (entities/optionset_names/dashboards/webresources/appmodules/include_ribbons/include_sitemap/include_global_optionset) for targeted PublishXml; pass nothing for PublishAll (async, org-wide lock).

WHEN TO USE:
- After metadata mutations with auto_publish=false, or when changes are not showing up
- Batch many changes then publish once at the end

RELATED TOOLS:
- get_system_jobs → track PublishAll async operation status
- get_tables / manage_app / manage_webresource → discover valid target identifiers
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entities` | `string` | No | `""` | Comma-separated entity Display Names or logical names (e.g. 'Account,contact'). Empty with no other targets = PublishAll. |
| `optionset_names` | `string` | No | `""` | Comma-separated global option set unique names (e.g. 'new_priority,new_status'). Use instead of include_global_optionset for targeted publish. |
| `include_ribbons` | `boolean` | No | `false` | Publish the application (global) ribbon. Entity-level ribbons are covered by 'entities'. |
| `dashboards` | `string` | No | `""` | Comma-separated system-form (dashboard) GUIDs to publish. |
| `webresources` | `string` | No | `""` | Comma-separated web resource GUIDs or logical names to publish. |
| `include_global_optionset` | `boolean` | No | `false` | Publish ALL global option sets at once. Prefer optionset_names for targeted publish. |
| `include_sitemap` | `boolean` | No | `false` | Also publish sitemap. |
| `appmodules` | `string` | No | `""` | Comma-separated appmodule GUIDs, Display Names, or unique names for model-driven apps. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entities": {
      "description": "Comma-separated entity Display Names or logical names (e.g. 'Account,contact'). Empty with no other targets = PublishAll.",
      "type": "string",
      "default": ""
    },
    "optionset_names": {
      "description": "Comma-separated global option set unique names (e.g. 'new_priority,new_status'). Use instead of include_global_optionset for targeted publish.",
      "type": "string",
      "default": ""
    },
    "include_ribbons": {
      "description": "Publish the application (global) ribbon. Entity-level ribbons are covered by 'entities'.",
      "type": "boolean",
      "default": false
    },
    "dashboards": {
      "description": "Comma-separated system-form (dashboard) GUIDs to publish.",
      "type": "string",
      "default": ""
    },
    "webresources": {
      "description": "Comma-separated web resource GUIDs or logical names to publish.",
      "type": "string",
      "default": ""
    },
    "include_global_optionset": {
      "description": "Publish ALL global option sets at once. Prefer optionset_names for targeted publish.",
      "type": "boolean",
      "default": false
    },
    "include_sitemap": {
      "description": "Also publish sitemap.",
      "type": "boolean",
      "default": false
    },
    "appmodules": {
      "description": "Comma-separated appmodule GUIDs, Display Names, or unique names for model-driven apps.",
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

- Make pending metadata changes visible after tools or imports that did not auto-publish (changes "not showing up" is the classic symptom).
- Batch many metadata edits first and publish once at the end — targeted PublishXml on exactly the touched entities, option sets, or web resources.
- Publish a specific model-driven app (`appmodules`), sitemap, or the application ribbon after app/navigation or ribbon work.
- Publish all global option sets at once, or just the named ones you changed via `optionset_names`.
- Check what a publish would target with dry-run mode before acquiring the publish lock.

## Notes

- Requires the System Administrator role — the gate error lists the roles the calling user currently has and how to get unblocked.
- With no targets passed, the tool runs PublishAll: asynchronous with an org-wide lock — the result returns `mode: "all_async"`, `status: "in_progress"`, and an `asyncOperationId`; check it with `get_system_jobs(record_id=...)`.
- With at least one target, the tool runs a synchronous targeted PublishXml (waits ~20 s): `mode: "specific"` and `status: "published"`/`"failed"`; one invalid name rejects the entire batch.
- Targets are validated up front: entities resolve by Display/logical name, appmodules by GUID/Display/unique name, web resources by GUID or unique name, dashboards accept GUIDs only, and `optionset_names` are unique names.
- Dry-run mode: returns a `[DryRun]` "Would PUBLISH ..." summary with the resolved target list and `status: "not_executed"` without publishing.
- Prefer `optionset_names` over `include_global_optionset=true` for targeted publishes; entity-level ribbons are covered by `entities`, the application (global) ribbon needs `include_ribbons=true`.

## Example

```json
{
  "entities": "Account,all_project",
  "optionset_names": "all_projectstatus",
  "include_sitemap": true
}
```

## Output

Success returns structured JSON (`PublishResult`) with a `[Success]`-prefixed `summary` line plus `mode` ("specific"/"all_async"), the resolved target fields (`entities`/`entityCount`, `appmodules`/`appModuleCount`, `includeGlobalOptionSets`, `includeSiteMap`), `status` ("published"/"in_progress"/"not_executed"), and `durationSeconds`; PublishAll adds `asyncOperationId` with a summary pointing at `get_system_jobs`. Errors return `[Error]` text with a `[Hint]` (e.g. "Use get_tables to list entities before calling publish_customizations" or the System Administrator gate) and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `publish_customizations` to publish only the account and project entities after my metadata changes."
- "Use `publish_customizations` to publish everything currently pending in the organization."
- "Check whether my last web resource change is live with `publish_customizations` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_table` |
| MCP title | `Create or update a Dataverse table` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageTableTool.cs` |
| Estimated token count | `~1113 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Create or update a Dataverse table. Auto-detects create vs update from the inputs (no entity_name param).
- UPDATE (entity exists): logical_name + optional display_name, display_collection_name, description, is_audit_enabled, is_quick_create_enabled, is_search_enabled.
- CREATE (new table): display_name + display_collection_name + solution_name (resolves publisher prefix). Auto-creates primary name attribute.
Technical names come from logical_name / schema_name or are auto-derived from display_name.

For publisher prefixes, create/update requirements and immutable properties, read docs://schema_tools_guide before changing metadata.

WHEN TO USE:
- Create a new custom table, or update mutable metadata of an existing one

RELATED TOOLS:
- get_tables → discover entities
- manage_column → add columns
- manage_relationship → 1:N / N:N
- manage_form → forms
- publish_customizations → batch publish after multiple metadata changes
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `display_name` | `string` | No | `""` | Singular display name (e.g. 'Project'). Required for CREATE. |
| `display_collection_name` | `string` | No | `""` | Plural (e.g. 'Projects'). Required: create. |
| `solution_name` | `string` | No | `""` | Required: create. |
| `description` | `string` | No | `""` | Optional table description. |
| `primary_attribute_name` | `string` | No | `""` | Auto-derived if omitted. [create-only] |
| `primary_attribute_display_name` | `string` | No | `"Name"` | Display label of the primary name column on create. Default 'Name'. |
| `ownership_type` | `string` | No | `"User"` | 'User' or 'Organization'. [create-only, immutable] |
| `table_type` | `string` | No | `"Standard"` | 'Standard' or 'Elastic' (Cosmos DB, no charts). [create-only, immutable] |
| `is_activity` | `boolean` | No | `false` | Activity entity. [create-only, immutable] |
| `has_notes` | `boolean` | No | `false` | Enable notes. [create-only] |
| `is_quick_create_enabled` | `boolean|null` | No | `null` | Enable quick create for this table. null = keep current on update. |
| `is_audit_enabled` | `boolean|null` | No | `null` | null = keep current (update). Default true on create. |
| `is_search_enabled` | `boolean|null` | No | `null` | Enable this table for Dataverse Search/Relevance Search (SyncToExternalSearchIndex). null = keep current on update; false by default on create unless specified. |
| `primary_attribute_max_length` | `integer` | No | `100` | 1-850. [create-only] |
| `schema_name` | `string` | No | `""` | SchemaName for the new table (e.g. 'all_InOne' or 'all_In_One'). If provided, used AS-IS as SchemaName (skip auto-derive). Caller responsible for casing. Create only — ignored on update. Must start with the publisher prefix. |
| `logical_name` | `string` | No | `""` | Update: identifies the existing table by display or logical name. Create: optional logical name override (e.g. 'all_in_one'), normalized to lowercase; must start with the solution publisher prefix and match the lowercase schema name. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "display_name": {
      "description": "Singular display name (e.g. 'Project'). Required for CREATE.",
      "type": "string",
      "default": ""
    },
    "display_collection_name": {
      "description": "Plural (e.g. 'Projects'). Required: create.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Required: create.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Optional table description.",
      "type": "string",
      "default": ""
    },
    "primary_attribute_name": {
      "description": "Auto-derived if omitted. [create-only]",
      "type": "string",
      "default": ""
    },
    "primary_attribute_display_name": {
      "description": "Display label of the primary name column on create. Default 'Name'.",
      "type": "string",
      "default": "Name"
    },
    "ownership_type": {
      "description": "'User' or 'Organization'. [create-only, immutable]",
      "type": "string",
      "default": "User"
    },
    "table_type": {
      "description": "'Standard' or 'Elastic' (Cosmos DB, no charts). [create-only, immutable]",
      "type": "string",
      "default": "Standard"
    },
    "is_activity": {
      "description": "Activity entity. [create-only, immutable]",
      "type": "boolean",
      "default": false
    },
    "has_notes": {
      "description": "Enable notes. [create-only]",
      "type": "boolean",
      "default": false
    },
    "is_quick_create_enabled": {
      "description": "Enable quick create for this table. null = keep current on update.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "is_audit_enabled": {
      "description": "null = keep current (update). Default true on create.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "is_search_enabled": {
      "description": "Enable this table for Dataverse Search/Relevance Search (SyncToExternalSearchIndex). null = keep current on update; false by default on create unless specified.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "primary_attribute_max_length": {
      "description": "1-850. [create-only]",
      "type": "integer",
      "default": 100
    },
    "schema_name": {
      "description": "SchemaName for the new table (e.g. 'all_InOne' or 'all_In_One'). If provided, used AS-IS as SchemaName (skip auto-derive). Caller responsible for casing. Create only — ignored on update. Must start with the publisher prefix.",
      "type": "string",
      "default": ""
    },
    "logical_name": {
      "description": "Update: identifies the existing table by display or logical name. Create: optional logical name override (e.g. 'all_in_one'), normalized to lowercase; must start with the solution publisher prefix and match the lowercase schema name.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | The tool description says to read docs://schema_tools_guide before changing table metadata — it documents publisher prefixes, create/update requirements, and the immutable property list. |

## When To Use

- Create a new custom table with display/collection names and let the tool resolve the publisher prefix from the solution, derive logical/schema names, and auto-create the primary name attribute.
- Take control of naming on create with `schema_name` / `logical_name` overrides when the auto-derived names would collide or read badly.
- Rename an existing table's display or collection name, or refresh its description.
- Toggle mutable table settings on an existing table: audit enablement, quick-create forms, or Dataverse Search indexing (`is_search_enabled`).
- Confirm what would change before writing by relying on the change diff and dry-run output.

## Notes

- Create vs update is auto-detected: `logical_name` that resolves to an existing table switches to update mode; creating requires `display_name` + `display_collection_name` + `solution_name`.
- Several properties are immutable after create (`ownership_type`, `table_type`, `is_activity`, `has_notes`, primary attribute name) — update mode ignores them and returns a warning for each; `is_audit_enabled`/`is_quick_create_enabled`/`is_search_enabled` are the mutable switches (pass `null`/omit to keep current).
- On create, `schema_name`/`logical_name` must start with the solution's publisher prefix (e.g. `all_In_One`); a derived logical name that already exists is a hard error rather than a silent overwrite.
- Special create behavior: `is_activity` forces user ownership, notes, and a Subject primary attribute; `table_type=Elastic` disables charts; audit defaults to true and Dataverse Search to false unless specified.
- After creating, the tool waits for metadata propagation and publishes the table; results include `metadataId`, `entitySetName`, `solutionName`, `createMode`, and `published`.
- `is_search_enabled` on update is skipped with a warning when `CanEnableSyncToExternalSearchIndex` is false for that table.
- Dry-run mode: both create and update return a `[DryRun]` summary with the planned changes and `status: "not_executed"`; an update with no effective changes returns success with an empty change set instead of writing.

## Example

```json
{
  "display_name": "Project",
  "display_collection_name": "Projects",
  "solution_name": "all_in_one",
  "ownership_type": "User",
  "description": "Delivery projects tracked per account"
}
```

## Output

Success returns structured JSON (`ManageTableResult`) with a `[Success]`-prefixed `summary` line plus `displayName`, `logicalName`, `schemaName`, `ownershipType`, `primaryAttributeName`, `metadataId`, `entitySetName`, `solutionName`, `published`, and `status` ("created"/"updated"); update adds a `changes` map of old/new values and `warnings[]` for ignored immutable inputs, and reports "No changes" when nothing differs. Errors return `[Error]` text with a `[Hint]` (e.g. "Use get_tables to list entities" or the publisher-prefix hint) and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_table` to create an Elastic table for IoT telemetry in my custom solution."
- "Use `manage_table` to rename the all_project table and turn on Dataverse Search for it."
- "Check what would change for the all_testmcptable table with `manage_table` and summarize what I should do next."

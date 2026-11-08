## Summary

| Field | Value |
|---|---|
| Tool name | `manage_relationship` |
| MCP title | `Manage Dataverse relationships` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRelationshipTool.cs` |
| Estimated token count | `~1131 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse 1:N, N:N relationships and polymorphic lookup targets.
create_1n auto-creates the lookup column; create_nn auto-creates the intersect entity; update adjusts cascade/menu/hierarchy; add_target/remove_target manage polymorphic lookup targets (remove_target deletes the target's data).
is_hierarchical: self-referential 1:N only (referenced=referencing), max 1/entity. Cascade presets: Parental (all Cascade) | Referential (NoCascade + RemoveLink) | ReferentialRestrictDelete (NoCascade + Restrict). Cascade types: Cascade | NoCascade | RemoveLink | Restrict | Active | UserOwned.

WHEN TO USE:
- Create a 1:N relationship (with auto lookup) or an N:N relationship (with auto intersect).
- Adjust cascade behaviors, relationship menu display, or hierarchy.
- Add or remove a polymorphic lookup target.

Read docs://schema_tools_guide before relationship changes for cascade, hierarchy and polymorphic lookup rules.

RELATED TOOLS:
- get_tables → discover relationships
- manage_column → lookup columns
- publish_customizations → batch publish after multiple relationship changes
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | create_1n / create_nn / update / delete / add_target / remove_target. |
| `relationship_name` | `string` | No | `""` | Schema name. Required: update/delete. Auto-generated on create. |
| `referenced_entity` | `string` | No | `""` | Parent (1:N create, add/remove target). |
| `referencing_entity` | `string` | No | `""` | Child (1:N create). |
| `entity1` | `string` | No | `""` | First entity for N:N. |
| `entity2` | `string` | No | `""` | Second entity for N:N. |
| `intersect_entity_name` | `string` | No | `""` | N:N intersect entity. Auto if empty. |
| `entity_name` | `string` | No | `""` | Entity with polymorphic lookup (add/remove target). |
| `attribute_name` | `string` | No | `""` | Polymorphic lookup logical name. |
| `cascade_preset` | `string` | No | `""` | Parental / Referential / ReferentialRestrictDelete. |
| `cascade_assign` | `string` | No | `""` | Override cascade Assign behavior. |
| `cascade_delete` | `string` | No | `""` | Override cascade Delete behavior. |
| `cascade_merge` | `string` | No | `""` | Override cascade Merge behavior. |
| `cascade_reparent` | `string` | No | `""` | Override cascade Reparent behavior. |
| `cascade_share` | `string` | No | `""` | Override cascade Share behavior. |
| `cascade_unshare` | `string` | No | `""` | Override cascade Unshare behavior. |
| `menu_behavior` | `string` | No | `""` | UseCollectionName / UseLabel / DoNotDisplay. |
| `menu_group` | `string` | No | `""` | Details / Sales / Service / Marketing. |
| `menu_order` | `integer` | No | `10000` | Associated relationship menu order for create_1n/create_nn/add_target; default 10000. For update, 10000 means leave the existing order unchanged. |
| `lookup_display_name` | `string` | No | `""` | 1:N create only. |
| `solution_name` | `string` | No | `""` | Required: create_1n, create_nn, add_target. |
| `is_hierarchical` | `boolean` | No | `false` | Self-referential 1:N (create_1n/update). 1 per entity, referenced=referencing. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "create_1n / create_nn / update / delete / add_target / remove_target.",
      "type": "string",
      "default": ""
    },
    "relationship_name": {
      "description": "Schema name. Required: update/delete. Auto-generated on create.",
      "type": "string",
      "default": ""
    },
    "referenced_entity": {
      "description": "Parent (1:N create, add/remove target).",
      "type": "string",
      "default": ""
    },
    "referencing_entity": {
      "description": "Child (1:N create).",
      "type": "string",
      "default": ""
    },
    "entity1": {
      "description": "First entity for N:N.",
      "type": "string",
      "default": ""
    },
    "entity2": {
      "description": "Second entity for N:N.",
      "type": "string",
      "default": ""
    },
    "intersect_entity_name": {
      "description": "N:N intersect entity. Auto if empty.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity with polymorphic lookup (add/remove target).",
      "type": "string",
      "default": ""
    },
    "attribute_name": {
      "description": "Polymorphic lookup logical name.",
      "type": "string",
      "default": ""
    },
    "cascade_preset": {
      "description": "Parental / Referential / ReferentialRestrictDelete.",
      "type": "string",
      "default": ""
    },
    "cascade_assign": {
      "description": "Override cascade Assign behavior.",
      "type": "string",
      "default": ""
    },
    "cascade_delete": {
      "description": "Override cascade Delete behavior.",
      "type": "string",
      "default": ""
    },
    "cascade_merge": {
      "description": "Override cascade Merge behavior.",
      "type": "string",
      "default": ""
    },
    "cascade_reparent": {
      "description": "Override cascade Reparent behavior.",
      "type": "string",
      "default": ""
    },
    "cascade_share": {
      "description": "Override cascade Share behavior.",
      "type": "string",
      "default": ""
    },
    "cascade_unshare": {
      "description": "Override cascade Unshare behavior.",
      "type": "string",
      "default": ""
    },
    "menu_behavior": {
      "description": "UseCollectionName / UseLabel / DoNotDisplay.",
      "type": "string",
      "default": ""
    },
    "menu_group": {
      "description": "Details / Sales / Service / Marketing.",
      "type": "string",
      "default": ""
    },
    "menu_order": {
      "description": "Associated relationship menu order for create_1n/create_nn/add_target; default 10000. For update, 10000 means leave the existing order unchanged.",
      "type": "integer",
      "default": 10000
    },
    "lookup_display_name": {
      "description": "1:N create only.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Required: create_1n, create_nn, add_target.",
      "type": "string",
      "default": ""
    },
    "is_hierarchical": {
      "description": "Self-referential 1:N (create_1n/update). 1 per entity, referenced=referencing.",
      "type": "boolean",
      "default": false
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | The tool description says to read docs://schema_tools_guide before relationship changes — it documents cascade presets/types, hierarchy rules, polymorphic lookup rules, and creation examples. |

## When To Use

- Model a parent/child link: `create_1n` creates the relationship and the lookup column on the child in one step, with a cascade preset and the related menu entry configured.
- Give two tables a many-to-many link: `create_nn` auto-creates the intersect entity with the naming derived from the solution prefix.
- Re-tune an existing relationship — switch cascade behaviors (or a preset), move the associated menu between groups, hide it, reorder it, or flag a self-referential relationship as hierarchical.
- Extend a customer/owner-style polymorphic lookup with another target table (`add_target`) or withdraw one (`remove_target`).
- Remove a relationship that is no longer needed after checking it with `get_tables` first.

## Notes

- `remove_target` is destructive: deleting the relationship discards all data stored under that lookup target — the dry-run result carries the same warning.
- `solution_name` is required for `create_1n`, `create_nn`, and `add_target` so the publisher prefix can be resolved; relationship, lookup, and intersect names are auto-derived from the prefix when omitted (truncated to 100 chars).
- Create/update results auto-publish the affected entity (`published` field) and report `metadataId`, `isAddToSolution`, and `addToSolutionMethod` ("SolutionUniqueName") for solution tracking.
- Creation retries on metadata lock contention; if it still fails, the error suggests a phased approach (tables → wait → columns → wait → relationships).
- `update` diffs against live metadata and returns old/new `changes`; it errors when nothing would change, and warns that N:N relationships do not support cascade changes.
- After `add_target`, existing form controls still show the old target list — remove and re-add the field on the form via `manage_form` to refresh it.
- Dry-run mode: every mutating action returns a `[DryRun]` summary (`status: "not_executed"`) without touching metadata.
- `is_hierarchical` is valid only for self-referential 1:N (referenced = referencing) and is limited to one per entity.

## Example

```json
{
  "action": "create_1n",
  "referenced_entity": "account",
  "referencing_entity": "all_project",
  "cascade_preset": "ReferentialRestrictDelete",
  "solution_name": "all_in_one"
}
```

## Output

Success returns structured JSON (`ManageRelationshipResult`) with a `[Success]`-prefixed `summary` line plus `relationshipName`, `relationshipType` ("OneToMany"/"ManyToMany"), referenced/referencing entities, `lookupAttributeName`, `metadataId`, cascade values, `solutionName`, `published`, and `status` ("Created"/"Updated"/"Deleted"/"TargetAdded"/"TargetRemoved"); `update` also returns a `changes` map of old/new values and `warnings[]` where applicable, and `remove_target` returns a data-loss warning. Errors return `[Error]` text with a `[Hint]` (e.g. "Read docs://schema_tools_guide for relationship creation examples") and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_relationship` to link projects to accounts with delete restricted on the parent."
- "Use `manage_relationship` to create a many-to-many relationship between contacts and marketing lists in my custom solution."
- "Check the cascade behavior of the all_account_project relationship with `manage_relationship` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `manage_schema` |
| MCP title | Manage Dataverse tables, columns, relationships, alternate keys, and global choices |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageSchemaTool.cs` |
| Estimated token count | ~3230 tokens (char_count/4, 2026-12-04) |
| Last verified | 2026-12-04 (installed CLI protocol metadata via MCP SDK, offline) |

## MCP Tool Description (Exact)

```text
Create or update Dataverse schema metadata: tables, columns (including lookups, choices, autonumbers, alternate keys, Power Fx/Calculated/Rollup formulas), 1:N/N:N/polymorphic relationships, composite alternate keys, and global choices.

RESOURCES & ACTIONS:
- 'table': upsert (default — auto-detects create vs update by logical_name), create, update, or enable_capabilities (8 one-way flags: has_notes, has_activities, has_feedback, change_tracking, is_bpf_enabled, is_connections_enabled, is_queues_enabled, is_sending_email_enabled; MCP Elicitation)
- 'column': upsert (default — auto-detects create vs update), create, or update
- 'relationship': create_1n | create_nn | update | delete | add_target | remove_target
- 'key': list (default) | detail | create (1–5 columns composite alternate key) | delete | reactivate
- 'choice': list | detail | create | update

(Table and column deletion are intentionally unsupported — remove dependencies first and delete in Power Apps Maker Portal.)

Read docs://schema_tools_guide (sections: table, key, column, relationship, choice) for full payload properties. Use inspect_metadata(resource='tables') to inspect existing schema and manage_admin(resource='publish') to publish changes.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'table', 'column', 'relationship', 'key', or 'choice'. |
| `action` | `string` | No | - | Action: table='upsert' (default)\|'create'\|'update'\|'enable_capabilities'; column='upsert' (default)\|'create'\|'update'; relationship='create_1n'\|'create_nn'\|'update'\|'delete'\|'add_target'\|'remove_target'; key='list' (default)\|'detail'\|'create'\|'delete'\|'reactivate'; choice='list'\|'detail'\|'create'\|'update'. |
| `entity_name` | `string \| null` | No | `null` | Table Display or logical name (required for column and key; optional for table/relationship polymorphic). |
| `name` | `string \| null` | No | `null` | Target name: table logical_name, column logical_name, relationship_name, key logical_name, or global choice optionset_name. |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name (required for creates and label-only choice adds). |
| `payload` | `object` | No | - | Resource-specific metadata properties JSON object. Read docs://schema_tools_guide for all keys. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'table', 'column', 'relationship', 'key', or 'choice'.",
      "type": "string",
      "enum": [
        "table",
        "column",
        "relationship",
        "key",
        "choice"
      ]
    },
    "action": {
      "description": "Action: table='upsert' (default)|'create'|'update'|'enable_capabilities'; column='upsert' (default)|'create'|'update'; relationship='create_1n'|'create_nn'|'update'|'delete'|'add_target'|'remove_target'; key='list' (default)|'detail'|'create'|'delete'|'reactivate'; choice='list'|'detail'|'create'|'update'.",
      "type": "string",
      "enum": [
        "upsert",
        "create",
        "update",
        "enable_capabilities",
        "create_1n",
        "create_nn",
        "delete",
        "add_target",
        "remove_target",
        "list",
        "detail",
        "reactivate"
      ]
    },
    "entity_name": {
      "description": "Table Display or logical name (required for column and key; optional for table/relationship polymorphic).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Target name: table logical_name, column logical_name, relationship_name, key logical_name, or global choice optionset_name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name (required for creates and label-only choice adds).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Resource-specific metadata properties JSON object. Read docs://schema_tools_guide for all keys.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "display_name": {
          "type": "string",
          "description": "Display label for a table, column, key, or global choice."
        },
        "display_collection_name": {
          "type": "string",
          "description": "table. Plural display label."
        },
        "description": {
          "type": "string",
          "description": "Table, column, or choice description."
        },
        "primary_attribute_name": {
          "type": "string",
          "description": "table. Primary column logical name."
        },
        "primary_attribute_display_name": {
          "type": "string",
          "description": "table. Primary column display label."
        },
        "primary_attribute_max_length": {
          "type": "integer",
          "description": "table. Primary text column maximum length."
        },
        "primary_attribute_schema_name": {
          "type": "string",
          "description": "table. Primary column schema name."
        },
        "ownership_type": {
          "type": "string",
          "description": "table. Record ownership model."
        },
        "table_type": {
          "type": "string",
          "description": "table. Dataverse table type."
        },
        "schema_name": {
          "type": "string",
          "description": "Table, column, or key schema name."
        },
        "logical_name": {
          "type": "string",
          "description": "Legacy logical name for a table, column, or key. Use top-level name."
        },
        "icon_vector_name": {
          "type": "string",
          "description": "table. SVG web resource name."
        },
        "is_quick_create_enabled": {
          "type": "boolean",
          "description": "table. Enable Quick Create."
        },
        "is_audit_enabled": {
          "type": "boolean",
          "description": "table or column (create only). Enable auditing on create; use manage_admin(resource='audit') to change auditing on existing tables or columns."
        },
        "is_duplicate_detection_enabled": {
          "type": "boolean",
          "description": "table. Enable duplicate detection."
        },
        "is_access_teams_enabled": {
          "type": "boolean",
          "description": "table. Enable access teams."
        },
        "is_document_management_enabled": {
          "type": "boolean",
          "description": "table. Enable document management."
        },
        "is_onenote_integration_enabled": {
          "type": "boolean",
          "description": "table. Enable OneNote integration."
        },
        "is_mail_merge_enabled": {
          "type": "boolean",
          "description": "table. Enable mail merge."
        },
        "is_custom_help_enabled": {
          "type": "boolean",
          "description": "table. Enable custom help."
        },
        "custom_help_url": {
          "type": "string",
          "description": "table. URL for custom help."
        },
        "is_mobile_offline_enabled": {
          "type": "boolean",
          "description": "table. Enable mobile offline support."
        },
        "is_available_offline": {
          "type": "boolean",
          "description": "table. Make the table available offline."
        },
        "is_visible_in_mobile": {
          "type": "boolean",
          "description": "table. Show the table in mobile."
        },
        "is_visible_in_mobile_client": {
          "type": "boolean",
          "description": "table. Show the table in the mobile client."
        },
        "is_read_only_in_mobile_client": {
          "type": "boolean",
          "description": "table. Make the table read-only on mobile."
        },
        "is_retention_enabled": {
          "type": "boolean",
          "description": "table. Enable long-term retention."
        },
        "attribute_type": {
          "type": "string",
          "description": "column. Dataverse column data type."
        },
        "required_level": {
          "type": "string",
          "description": "column. Requirement level such as None, Recommended, or ApplicationRequired."
        },
        "max_length": {
          "type": "integer",
          "description": "column. Maximum text length."
        },
        "min_value": {
          "type": "number",
          "description": "column. Minimum numeric value."
        },
        "max_value": {
          "type": "number",
          "description": "column. Maximum numeric value."
        },
        "precision": {
          "type": "integer",
          "description": "column. Number of decimal places."
        },
        "format": {
          "type": "string",
          "description": "column. Text, numeric, or date/time format."
        },
        "behavior": {
          "type": "string",
          "description": "column. Date/time behavior."
        },
        "precision_source": {
          "type": "integer",
          "description": "column. Money precision source code."
        },
        "options": {
          "type": [
            "array",
            "string"
          ],
          "description": "Initial options. For a column use an array; for a global choice use semicolon-separated labels or value:label pairs.",
          "items": {
            "type": "object",
            "description": "Choice option.",
            "properties": {
              "label": {
                "type": "string",
                "description": "Option label."
              },
              "value": {
                "type": "integer",
                "description": "Numeric option value."
              },
              "state": {
                "type": "integer",
                "description": "Linked state code for a Status Reason option."
              }
            },
            "additionalProperties": true
          }
        },
        "global_optionset_name": {
          "type": "string",
          "description": "column. Global choice unique name."
        },
        "lookup_target": {
          "type": "string",
          "description": "column. Target table logical name."
        },
        "lookup_relationship_name": {
          "type": "string",
          "description": "column. Lookup relationship schema name."
        },
        "true_label": {
          "type": "string",
          "description": "column. Label for true."
        },
        "false_label": {
          "type": "string",
          "description": "column. Label for false."
        },
        "add_options": {
          "type": [
            "array",
            "string"
          ],
          "description": "Options to add. Use the same format as options.",
          "items": {
            "type": "object",
            "description": "Choice option.",
            "properties": {
              "label": {
                "type": "string",
                "description": "Option label."
              },
              "value": {
                "type": "integer",
                "description": "Numeric option value."
              },
              "state": {
                "type": "integer",
                "description": "Linked state code for a Status Reason option."
              }
            },
            "additionalProperties": true
          }
        },
        "update_options": {
          "type": [
            "array",
            "string"
          ],
          "description": "Options to update. For a column use an array; for a global choice use semicolon-separated Old:New pairs.",
          "items": {
            "type": "object",
            "description": "Choice option.",
            "properties": {
              "label": {
                "type": "string",
                "description": "Option label."
              },
              "value": {
                "type": "integer",
                "description": "Numeric option value."
              },
              "state": {
                "type": "integer",
                "description": "Linked state code for a Status Reason option."
              }
            },
            "additionalProperties": true
          }
        },
        "delete_options": {
          "type": [
            "array",
            "string"
          ],
          "description": "column. Option values to delete.",
          "items": {
            "type": "integer"
          }
        },
        "is_valid_for_advanced_find": {
          "type": "boolean",
          "description": "column. Expose the column in Advanced Find."
        },
        "is_secured": {
          "type": "boolean",
          "description": "column. Enable field-level security."
        },
        "is_sortable": {
          "type": "boolean",
          "description": "column. Allow sorting where supported."
        },
        "default_value": {
          "description": "column. Default value in the format accepted for the selected column type."
        },
        "formula_definition": {
          "type": "string",
          "description": "column. Formula definition."
        },
        "formula_source_type": {
          "type": "string",
          "description": "column. Formula source type."
        },
        "can_store_full_image": {
          "type": "boolean",
          "description": "column. Store the full-size image."
        },
        "auto_number_format": {
          "type": "string",
          "description": "column. Autonumber template."
        },
        "clear_auto_number": {
          "type": "boolean",
          "description": "column. Remove the autonumber template."
        },
        "auto_number_seed": {
          "type": "integer",
          "description": "column. Next autonumber sequence seed."
        },
        "formula_expression": {
          "type": "string",
          "description": "column. Power Fx formula expression."
        },
        "raw_formula_definition": {
          "type": "string",
          "description": "column. Raw formula definition."
        },
        "relationship_name": {
          "type": "string",
          "description": "relationship. Legacy schema name selector. Use top-level name."
        },
        "referenced_entity": {
          "type": "string",
          "description": "relationship. Referenced table."
        },
        "referencing_entity": {
          "type": "string",
          "description": "relationship. Referencing table."
        },
        "entity1": {
          "type": "string",
          "description": "relationship create_nn. First participating table."
        },
        "entity2": {
          "type": "string",
          "description": "relationship create_nn. Second participating table."
        },
        "intersect_entity_name": {
          "type": "string",
          "description": "relationship create_nn. Intersect table name."
        },
        "attribute_name": {
          "type": "string",
          "description": "relationship. Lookup column logical name."
        },
        "cascade_preset": {
          "type": "string",
          "description": "relationship. Preset for cascading operations."
        },
        "cascade_assign": {
          "type": "string",
          "description": "relationship. Cascade behavior for assign."
        },
        "cascade_delete": {
          "type": "string",
          "description": "relationship. Cascade behavior for delete."
        },
        "cascade_merge": {
          "type": "string",
          "description": "relationship. Cascade behavior for merge."
        },
        "cascade_reparent": {
          "type": "string",
          "description": "relationship. Cascade behavior for reparent."
        },
        "cascade_share": {
          "type": "string",
          "description": "relationship. Cascade behavior for share."
        },
        "cascade_unshare": {
          "type": "string",
          "description": "relationship. Cascade behavior for unshare."
        },
        "menu_behavior": {
          "type": "string",
          "description": "relationship. Associated menu behavior."
        },
        "menu_group": {
          "type": "string",
          "description": "relationship. Associated menu group."
        },
        "menu_order": {
          "type": "integer",
          "description": "relationship. Associated menu order.",
          "default": 10000
        },
        "lookup_display_name": {
          "type": "string",
          "description": "relationship. Display label for the generated lookup."
        },
        "is_hierarchical": {
          "type": "boolean",
          "description": "relationship. Enable hierarchy.",
          "default": false
        },
        "optionset_name": {
          "type": "string",
          "description": "choice. Legacy global choice selector. Use top-level name."
        },
        "filter": {
          "type": "string",
          "description": "choice list. Filter by name or label."
        },
        "remove_options": {
          "type": "string",
          "description": "choice. Comma-separated option labels or integer values."
        },
        "option_colors": {
          "type": "string",
          "description": "choice. Semicolon-separated label:#RRGGBB or value:#RRGGBB entries."
        },
        "has_notes": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable notes."
        },
        "has_activities": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable activities."
        },
        "has_feedback": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable feedback."
        },
        "change_tracking": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable change tracking."
        },
        "is_bpf_enabled": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable business process flows."
        },
        "is_connections_enabled": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable connections."
        },
        "is_queues_enabled": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable queues."
        },
        "is_sending_email_enabled": {
          "type": "boolean",
          "description": "table enable_capabilities. Enable email."
        },
        "key_attributes": {
          "type": "array",
          "description": "key. Column logical names in the alternate key.",
          "items": {
            "type": "string"
          }
        }
      }
    },
    "env": {
      "description": "Optional .env connection group: numeric id (\"1\"), alias (\"prod\"), or \"default\". Omit for startup connection. Call get_context(action='connections') to list groups.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    }
  },
  "required": [
    "resource"
  ]
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | Referenced by tool metadata. Rules, type matrices, and immutable property lists for schema tools. Read before complex table, column, or relationship changes and when resolving schema errors. |

## When To Use

Create or update table schema, relationships, alternate keys, and global choices.

## Notes

- Use inspect_metadata for discovery and manage_admin with resource publish for explicit publication.
- One-way table capabilities, relationship delete/remove_target, alternate key deletion, and removing existing choice values follow the Elicitation policy.
- To change auditing on an existing table or column, use manage_admin with resource audit. To change a table’s search indexing, use resource search_index on manage_admin. Manage alternate keys through the key resource.
- Table and column actions support upsert, create and update. Table or column deletion is unavailable here.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.

## Example

```json
{
  "resource": "key",
  "action": "list",
  "entity_name": "account"
}
```

```json
{
  "resource": "choice",
  "action": "detail",
  "name": "sample_priority"
}
```

## Output

Returns schema operation results or metadata. Key listings include index status. Inspect tables after changes to verify the resulting published schema.

## Prompt Examples

- "List the alternate keys on Account and their index status."
- "Show the options for the sample_priority global choice."
- "Check the required fields to add a new lookup to Account."

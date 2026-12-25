## Summary

| Field | Value |
|---|---|
| Tool name | `manage_schema` |
| MCP title | `Manage Dataverse tables, columns, relationships, alternate keys, and global choices` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageSchemaTool.cs` |
| Estimated token count | `~4085 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Dataverse tables, columns (lookup, choice, autonumber, Power Fx/calculated/rollup), relationships, attribute_map, alternate keys and global choices.
- table: upsert (default) | create | update | delete (two-factor MCP Elicitation) | enable_capabilities (one-way) | virtual_events
- column: upsert (default) | create | update | delete | undo | reorder | update_external_values | update_state_labels | validate_formula | check_rollup_limits | inspect_prompt
- relationship: create_1n | create_nn | update | delete | undo | add_target | remove_target
- attribute_map: list (default) | detail | create | delete (entitymap/attributemap column mappings)
- key: list (default) | detail | create | delete | undo | reactivate (optional lcid and wait_for_index)
- choice: list | detail | create | update | delete | undo | reorder | update_external_values | update_option_descriptions
- team_template: list (default) | detail | create | update | delete (access team templates by entity)
Optional read_instruction (name | sections):
- docs://schema_tools_guide | sections: table, table_options; table_virtual_events, table_delete; column, column_formula; column_status; column_autonumber; relationship, attribute_map, key, choice
Inspect: inspect_metadata(resource='tables'). Publish: manage_admin(resource='publish').
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `entity_name` | `string | null` | No | `null` | Display/logical name for column, key, virtual_events (or name for events) |
| `name` | `string | null` | No | `null` | Target logical name, relationship name or global optionset_name |
| `solution_name` | `string | null` | No | `null` | Unmanaged display/unique name for creates and label-only choice adds |
| `payload` | `object` | No | - | - |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "table",
        "column",
        "relationship",
        "attribute_map",
        "key",
        "choice",
        "team_template"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "upsert",
        "create",
        "update",
        "enable_capabilities",
        "virtual_events",
        "create_1n",
        "create_nn",
        "delete",
        "undo",
        "add_target",
        "remove_target",
        "list",
        "detail",
        "reactivate",
        "reorder",
        "update_external_values",
        "update_state_labels",
        "update_option_descriptions",
        "validate_formula",
        "check_rollup_limits",
        "inspect_prompt"
      ]
    },
    "entity_name": {
      "description": "Display/logical name for column, key, virtual_events (or name for events)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Target logical name, relationship name or global optionset_name",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged display/unique name for creates and label-only choice adds",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "display_name": {
          "type": "string",
          "description": "table/column/key/choice"
        },
        "display_collection_name": {
          "type": "string",
          "description": "table plural"
        },
        "description": {
          "type": "string"
        },
        "primary_attribute_name": {
          "type": "string",
          "description": "table: logical name"
        },
        "primary_attribute_display_name": {
          "type": "string"
        },
        "primary_attribute_max_length": {
          "type": "integer"
        },
        "primary_attribute_schema_name": {
          "type": "string"
        },
        "ownership_type": {
          "type": "string",
          "description": "Virtual requires Organization",
          "default": "User",
          "enum": [
            "User",
            "Organization"
          ]
        },
        "table_type": {
          "type": "string",
          "description": "table",
          "default": "Standard",
          "enum": [
            "Standard",
            "Elastic",
            "Activity",
            "Virtual"
          ]
        },
        "data_provider_id": {
          "type": "string",
          "description": "Virtual: EntityDataProvider GUID"
        },
        "data_source_id": {
          "type": "string",
          "description": "Virtual: EntityDataSource GUID"
        },
        "external_name": {
          "type": "string",
          "description": "Virtual table/column source name"
        },
        "external_collection_name": {
          "type": "string",
          "description": "Virtual entity set"
        },
        "primary_id_external_name": {
          "type": "string",
          "description": "Virtual create: external primary ID"
        },
        "primary_attribute_external_name": {
          "type": "string",
          "description": "Virtual create: external primary name"
        },
        "schema_name": {
          "type": "string",
          "description": "Table/column/key. Key create: exact prefixed snake_case to skip derivation"
        },
        "icon_vector_name": {
          "type": "string",
          "description": "table. SVG web resource name."
        },
        "icon_small_name": {
          "type": "string",
          "description": "table. Legacy 16x16 raster web resource name (not GUID/binary)."
        },
        "icon_medium_name": {
          "type": "string",
          "description": "table. Legacy 32x32 raster web resource name (not GUID/binary)."
        },
        "icon_large_name": {
          "type": "string",
          "description": "table. Legacy 64x64 raster web resource name (not GUID/binary)."
        },
        "activity_type_mask": {
          "type": "integer",
          "description": "table create only (custom Activity): 1 shown in activity menu (default), 0 hidden; rejected on update",
          "enum": [
            0,
            1
          ]
        },
        "entity_color": {
          "type": "string",
          "description": "table create/update: #RRGGBB hex color (case-insensitive, preserves leading zeros; omit to keep current)"
        },
        "is_quick_create_enabled": {
          "type": "boolean"
        },
        "is_audit_enabled": {
          "type": "boolean",
          "description": "create only; existing: manage_admin audit"
        },
        "is_duplicate_detection_enabled": {
          "type": "boolean"
        },
        "is_access_teams_enabled": {
          "type": "boolean"
        },
        "is_document_management_enabled": {
          "type": "boolean"
        },
        "is_onenote_integration_enabled": {
          "type": "boolean"
        },
        "is_mail_merge_enabled": {
          "type": "boolean"
        },
        "is_custom_help_enabled": {
          "type": "boolean"
        },
        "custom_help_url": {
          "type": "string"
        },
        "is_mobile_offline_enabled": {
          "type": "boolean"
        },
        "is_available_offline": {
          "type": "boolean"
        },
        "is_visible_in_mobile": {
          "type": "boolean"
        },
        "is_visible_in_mobile_client": {
          "type": "boolean"
        },
        "is_read_only_in_mobile_client": {
          "type": "boolean"
        },
        "is_retention_enabled": {
          "type": "boolean",
          "description": "enable after creation"
        },
        "is_archival_enabled": {
          "type": "boolean",
          "description": "table update: archival flag distinct from is_retention_enabled"
        },
        "auto_route_to_owner_queue": {
          "type": "boolean",
          "description": "table update: requires IsValidForQueue=true"
        },
        "is_ms_teams_integration_enabled": {
          "type": "boolean",
          "description": "table update: Teams integration flag"
        },
        "is_enabled_for_external_channels": {
          "type": "boolean",
          "description": "table update: external channels flag (independent of Teams)"
        },
        "managed_properties": {
          "type": "object",
          "properties": {
            "is_customizable": {
              "type": "boolean"
            },
            "can_create_attributes": {
              "type": "boolean"
            },
            "can_create_views": {
              "type": "boolean"
            },
            "can_create_forms": {
              "type": "boolean"
            }
          },
          "additionalProperties": true,
          "description": "table update: allowlisted BooleanManagedProperty values (requires CanBeChanged=true)"
        },
        "is_interaction_centric_enabled": {
          "type": "boolean",
          "description": "interactive dashboards"
        },
        "enforce_state_transitions": {
          "type": "boolean",
          "description": "table/statuscode via temporary solution import"
        },
        "status_transitions": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "entity_name": {
                "type": "string"
              },
              "enforce_state_transitions": {
                "type": "boolean"
              },
              "update_options": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "value": {
                      "type": [
                        "integer",
                        "string"
                      ]
                    },
                    "label": {
                      "type": "string"
                    },
                    "allowed_transitions": {
                      "type": "array",
                      "items": {
                        "type": [
                          "integer",
                          "string"
                        ]
                      }
                    }
                  }
                }
              }
            }
          },
          "description": "table update: batch status transitions"
        },
        "attribute_type": {
          "type": "string",
          "description": "column",
          "enum": [
            "string",
            "memo",
            "integer",
            "bigint",
            "decimal",
            "money",
            "float",
            "boolean",
            "datetime",
            "lookup",
            "customer",
            "picklist",
            "multipicklist",
            "image",
            "file"
          ]
        },
        "required_level": {
          "type": "string",
          "description": "column",
          "enum": [
            "None",
            "Recommended",
            "ApplicationRequired"
          ]
        },
        "max_length": {
          "type": "integer"
        },
        "min_value": {
          "type": "number"
        },
        "max_value": {
          "type": "number"
        },
        "precision": {
          "type": "integer"
        },
        "format": {
          "type": "string",
          "enum": [
            "Text",
            "Email",
            "Url",
            "Phone",
            "TextArea",
            "TickerSymbol",
            "RichText",
            "Json",
            "PhoneticGuide",
            "VersionNumber",
            "None",
            "Duration",
            "TimeZone",
            "Language",
            "Locale",
            "DateOnly",
            "DateAndTime"
          ]
        },
        "ime_mode": {
          "type": "string",
          "description": "column (string/memo/datetime/decimal/double/money only; omit = unchanged)",
          "enum": [
            "Auto",
            "Inactive",
            "Active",
            "Disabled"
          ]
        },
        "behavior": {
          "type": "string",
          "enum": [
            "UserLocal",
            "DateOnly",
            "TimeZoneIndependent"
          ]
        },
        "precision_source": {
          "type": "integer",
          "description": "money: 0 attr, 1 org, 2 currency",
          "enum": [
            0,
            1,
            2
          ]
        },
        "options": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "label": {
                "type": "string"
              },
              "value": {
                "type": "integer"
              },
              "state": {
                "type": "integer"
              },
              "color": {
                "type": "string"
              },
              "allowed_transitions": {
                "type": "array",
                "items": {
                  "type": [
                    "integer",
                    "string"
                  ]
                }
              }
            },
            "additionalProperties": true
          },
          "description": "column array or choice semicolon list"
        },
        "global_optionset_name": {
          "type": "string",
          "description": "choice unique name"
        },
        "lookup_target": {
          "type": "string",
          "description": "target logical name"
        },
        "lookup_relationship_name": {
          "type": "string",
          "description": "rel schema name"
        },
        "true_label": {
          "type": "string"
        },
        "false_label": {
          "type": "string"
        },
        "true_color": {
          "type": "string",
          "description": "boolean TrueOption hex color (#RRGGBB)"
        },
        "false_color": {
          "type": "string",
          "description": "boolean FalseOption hex color (#RRGGBB)"
        },
        "true_description": {
          "type": "string",
          "description": "boolean TrueOption description"
        },
        "false_description": {
          "type": "string",
          "description": "boolean FalseOption description"
        },
        "add_options": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "label": {
                "type": "string"
              },
              "value": {
                "type": "integer"
              },
              "state": {
                "type": "integer"
              },
              "color": {
                "type": "string"
              },
              "allowed_transitions": {
                "type": "array",
                "items": {
                  "type": [
                    "integer",
                    "string"
                  ]
                }
              }
            },
            "additionalProperties": true
          },
          "description": "same as options"
        },
        "update_options": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "label": {
                "type": "string"
              },
              "value": {
                "type": "integer"
              },
              "state": {
                "type": "integer"
              },
              "color": {
                "type": "string"
              },
              "allowed_transitions": {
                "type": "array",
                "items": {
                  "type": [
                    "integer",
                    "string"
                  ]
                }
              }
            },
            "additionalProperties": true
          },
          "description": "or Old:New;..."
        },
        "delete_options": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "integer"
          },
          "description": "option codes"
        },
        "is_valid_for_advanced_find": {
          "type": "boolean"
        },
        "is_secured": {
          "type": "boolean"
        },
        "is_sortable": {
          "type": "boolean"
        },
        "is_global_filter_enabled": {
          "type": "boolean"
        },
        "default_value": {
          "description": "column default"
        },
        "can_store_full_image": {
          "type": "boolean"
        },
        "is_primary_image": {
          "type": "boolean"
        },
        "auto_number_format": {
          "type": "string"
        },
        "clear_auto_number": {
          "type": "boolean"
        },
        "auto_number_seed": {
          "type": "integer",
          "description": "next sequence"
        },
        "formula_expression": {
          "type": "string",
          "description": "Power Fx"
        },
        "calculated_definition": {
          "type": "object",
          "properties": {
            "value": {
              "type": "object",
              "properties": {
                "field": {
                  "type": "string"
                },
                "literal": {
                  "description": "literal"
                },
                "fn": {
                  "type": "string"
                },
                "op": {
                  "type": "string"
                }
              },
              "additionalProperties": true
            },
            "branches": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "logic": {
                    "type": "string",
                    "enum": [
                      "and",
                      "or"
                    ]
                  },
                  "is_else": {
                    "type": "boolean"
                  }
                },
                "additionalProperties": true
              }
            }
          },
          "additionalProperties": true,
          "description": "Calculated Column JSON ({value}|{branches}); see column_formula"
        },
        "rollup_definition": {
          "type": "object",
          "properties": {
            "use_hierarchy": {
              "type": "boolean",
              "default": false
            },
            "hierarchy_relationship": {
              "type": "string"
            },
            "related_entity": {
              "type": "string"
            },
            "relationship": {
              "type": "string"
            },
            "aggregate": {
              "type": "object",
              "properties": {
                "function": {
                  "type": "string",
                  "enum": [
                    "count",
                    "sum",
                    "average",
                    "minimum",
                    "maximum"
                  ]
                },
                "field": {
                  "type": "string"
                }
              },
              "additionalProperties": true
            }
          },
          "additionalProperties": true,
          "description": "Rollup Column JSON ({related_entity?,relationship?,aggregate,source_filter?,related_filter?,use_hierarchy?}); see column_formula"
        },
        "referenced_entity": {
          "type": "string",
          "description": "relationship"
        },
        "referencing_entity": {
          "type": "string",
          "description": "relationship"
        },
        "entity1": {
          "type": "string",
          "description": "create_nn"
        },
        "entity2": {
          "type": "string",
          "description": "create_nn"
        },
        "intersect_entity_name": {
          "type": "string",
          "description": "create_nn"
        },
        "team_template_id": {
          "type": "string",
          "description": "team_template GUID"
        },
        "access_rights": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "team_template rights"
        },
        "default_access_rights_mask": {
          "type": "integer",
          "description": "team_template access rights bitmask"
        },
        "attribute_name": {
          "type": "string",
          "description": "lookup logical name"
        },
        "cascade_preset": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Parental",
            "Referential",
            "ReferentialRestrictDelete"
          ]
        },
        "cascade_assign": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_delete": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_merge": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_reparent": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_share": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_unshare": {
          "type": "string",
          "description": "rel/lookup",
          "enum": [
            "Cascade",
            "NoCascade",
            "RemoveLink",
            "Restrict",
            "Active",
            "UserOwned"
          ]
        },
        "cascade_rollup_view": {
          "type": "string",
          "description": "relationship: Activity Associated View rollup",
          "enum": [
            "NoCascade",
            "Cascade"
          ]
        },
        "menu_behavior": {
          "type": "string",
          "description": "relationship",
          "enum": [
            "UseCollectionName",
            "UseLabel",
            "DoNotDisplay"
          ]
        },
        "menu_group": {
          "type": "string",
          "description": "relationship",
          "enum": [
            "Details",
            "Sales",
            "Service",
            "Marketing"
          ]
        },
        "menu_order": {
          "type": "integer",
          "description": "relationship",
          "default": 10000
        },
        "menu_label": {
          "type": "string",
          "description": "relationship: required when menu_behavior='UseLabel'"
        },
        "menu_label_lcid": {
          "type": "integer",
          "description": "relationship: menu_label LCID",
          "default": 1033
        },
        "entity1_menu": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "behavior": {
              "type": "string",
              "enum": [
                "UseCollectionName",
                "UseLabel",
                "DoNotDisplay"
              ]
            },
            "group": {
              "type": "string",
              "enum": [
                "Details",
                "Sales",
                "Service",
                "Marketing"
              ]
            },
            "order": {
              "type": "integer"
            },
            "label": {
              "type": "string"
            },
            "lcid": {
              "type": "integer"
            }
          },
          "additionalProperties": true,
          "description": "relationship N:N: Entity1AssociatedMenuConfiguration"
        },
        "entity2_menu": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "behavior": {
              "type": "string",
              "enum": [
                "UseCollectionName",
                "UseLabel",
                "DoNotDisplay"
              ]
            },
            "group": {
              "type": "string",
              "enum": [
                "Details",
                "Sales",
                "Service",
                "Marketing"
              ]
            },
            "order": {
              "type": "integer"
            },
            "label": {
              "type": "string"
            },
            "lcid": {
              "type": "integer"
            }
          },
          "additionalProperties": true,
          "description": "relationship N:N: Entity2AssociatedMenuConfiguration"
        },
        "menu_side": {
          "type": "string",
          "description": "relationship N:N: 'entity1' or 'entity2' (explicit side for self-referencing N:N)"
        },
        "lookup_display_name": {
          "type": "string",
          "description": "lookup label"
        },
        "is_hierarchical": {
          "type": "boolean",
          "description": "relationship: explicit true/false on update; omit to preserve"
        },
        "filter": {
          "type": "string",
          "description": "choice list"
        },
        "remove_options": {
          "type": "string",
          "description": "choice CSV"
        },
        "option_colors": {
          "type": "string",
          "description": "choice only: label/value:#RRGGBB;... (column: item color)"
        },
        "option_order": {
          "type": "array",
          "items": {
            "type": "integer"
          },
          "description": "choice/column reorder: exact permutation of integer option values (blocks statuscode/statecode)"
        },
        "external_values": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "value": {
                "type": "integer",
                "description": "Option integer value"
              },
              "external_value": {
                "type": "string",
                "description": "ExternalValue string"
              }
            },
            "additionalProperties": true
          },
          "description": "choice/column update_external_values: [{value, external_value}] via Web API UpdateOptionValue"
        },
        "state_labels": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "value": {
                "type": "integer",
                "description": "State integer value"
              },
              "label": {
                "type": "string",
                "description": "New state label"
              },
              "description": {
                "type": "string",
                "description": "Optional state description"
              },
              "lcid": {
                "type": "integer",
                "description": "Language LCID",
                "default": 1033
              },
              "default_status_code": {
                "type": "integer",
                "description": "Optional DefaultStatusCode"
              }
            },
            "additionalProperties": true
          },
          "description": "column update_state_labels (statecode only): [{value, label, description?, lcid?, default_status_code?}]"
        },
        "option_descriptions": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "value": {
                "type": "integer",
                "description": "Option integer value"
              },
              "description": {
                "type": "string",
                "description": "Option description"
              },
              "lcid": {
                "type": "integer",
                "description": "Language LCID",
                "default": 1033
              }
            },
            "additionalProperties": true
          },
          "description": "choice update / update_option_descriptions: [{value, description, lcid?}]"
        },
        "source_entity": {
          "type": "string",
          "description": "attribute_map: source table logical name"
        },
        "target_entity": {
          "type": "string",
          "description": "attribute_map: target table logical name"
        },
        "source_attribute": {
          "type": "string",
          "description": "attribute_map: source column logical name"
        },
        "target_attribute": {
          "type": "string",
          "description": "attribute_map: target column logical name"
        },
        "entity_map_id": {
          "type": "string",
          "description": "attribute_map: entitymap GUID"
        },
        "attribute_map_id": {
          "type": "string",
          "description": "attribute_map: attributemap GUID"
        },
        "include_system": {
          "type": "boolean",
          "description": "attribute_map list: include system mappings",
          "default": false
        },
        "max_records": {
          "type": "integer",
          "description": "attribute_map list: max mappings returned",
          "default": 100
        },
        "lcid": {
          "type": "integer",
          "description": "key create/undo: verified provisioned language LCID (omit for org default / backup labels)",
          "minimum": 1
        },
        "wait_for_index": {
          "type": "boolean",
          "description": "key create/reactivate: poll EntityKeyIndexStatus until Active/Failed/timeout",
          "default": false
        },
        "timeout_seconds": {
          "type": "integer",
          "description": "key wait_for_index: bounded wait seconds (1-600)",
          "default": 60,
          "minimum": 1
        },
        "poll_interval_ms": {
          "type": "integer",
          "description": "key wait_for_index: poll interval ms (100-60000)",
          "default": 2000,
          "minimum": 100
        },
        "on_external_created": {
          "type": "boolean"
        },
        "on_external_updated": {
          "type": "boolean"
        },
        "on_external_deleted": {
          "type": "boolean"
        },
        "has_notes": {
          "type": "boolean"
        },
        "has_activities": {
          "type": "boolean"
        },
        "has_feedback": {
          "type": "boolean"
        },
        "change_tracking": {
          "type": "boolean"
        },
        "is_bpf_enabled": {
          "type": "boolean"
        },
        "is_connections_enabled": {
          "type": "boolean"
        },
        "is_queues_enabled": {
          "type": "boolean"
        },
        "is_sending_email_enabled": {
          "type": "boolean"
        },
        "is_sla_enabled": {
          "type": "boolean"
        },
        "key_attributes": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "key columns"
        },
        "backup_path": {
          "type": "string",
          "description": "undo v2 file"
        },
        "publish": {
          "type": "boolean",
          "description": "false to batch publish",
          "default": true
        }
      }
    },
    "env": {
      "description": "Env ID/alias (omit=startup)",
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

This tool does not require any MCP resources.

## When To Use

- Create, update, delete, or enable one-way capabilities on Dataverse tables (`resource: "table"`).
- Create, update, delete, or restore deleted local choice options on table columns — including lookups, choices, autonumbers, images, and Calculated/Rollup/Power Fx formula columns (`resource: "column"`).
- Create, update, or delete 1:N, N:N, and polymorphic lookup relationships (`resource: "relationship"`), manage composite alternate keys (`resource: "key"`), and manage global choices (`resource: "choice"`).

## Notes

- Use `inspect_metadata(resource='tables')` to inspect existing schema before editing and `manage_admin(resource='publish')` to publish schema changes afterward.
- One-way table capabilities (`table` `enable_capabilities`: `has_notes`, `has_activities`, `has_feedback`, `change_tracking`, `is_bpf_enabled`, `is_connections_enabled`, `is_queues_enabled`, `is_sending_email_enabled`) and destructive deletes (`table`, `column`, `relationship`, `key`, `choice`) run dependency checks and require interactive MCP Elicitation (two-factor confirmation for `table` and `choice` delete).
- `key` (`create` supports 1–5 columns; pass explicit prefixed `payload.schema_name` to avoid auto-derivation from `display_name`), `choice`, and local `column` option deletes write Envelope v2 backups and support `action: "undo"` with `payload.backup_path`.
- To change auditing on existing tables or columns, use `manage_admin(resource='audit')`; `payload.is_audit_enabled` on `manage_schema` applies on create.
- Optional instruction guide via `read_instruction`: `docs://schema_tools_guide` (sections: `table`, `column`, `column_autonumber`, `relationship`, `key`, `choice`).
- Replaces the former standalone tools `manage_table`, `manage_column`, `manage_relationship`, and `manage_choice` (and adds `key`, table/column/choice delete, and `enable_capabilities`).

## Example

```json
{
  "resource": "column",
  "action": "create",
  "entity_name": "account",
  "name": "contoso_tier",
  "solution_name": "ContosoCore",
  "payload": {
    "attribute_type": "Picklist",
    "display_name": "Customer Tier",
    "options": [
      {
        "label": "Standard"
      },
      {
        "label": "Gold"
      },
      {
        "label": "Platinum"
      }
    ]
  }
}
```

## Output

Returns a structured JSON object describing the created, updated, deleted, reactivated, or restored metadata artifact (logical/schema names, MetadataId, relationship/key/option details, and any backup path) with a `[Success]`, `[DryRun]`, or `[Error]` summary.

## Prompt Examples

- "Use `manage_schema` to create a custom table `contoso_Ticket` with a primary `Subject` column in solution `ContosoCore`."
- "Add an autonumber column `contoso_ticketnumber` on `contoso_ticket` using `manage_schema` (`resource='column'`)."
- "Create a composite alternate key on `account` using `accountnumber` and `contoso_region` with `manage_schema` (`resource='key'`)."

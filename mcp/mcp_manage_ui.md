## Summary

| Field | Value |
|---|---|
| Tool name | `manage_ui` |
| MCP title | `Manage Dataverse forms, dialogs, dashboards, themes, views, charts, model-driven apps, sitemaps, and offline profiles` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageUiTool.cs` |
| Estimated token count | `~5062 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Manage model-driven app UI artifacts.
| Resource | Actions | Key params |
| --- | --- | --- |
| form | list, detail, navigation_list, create, update, rename, copy, get_roles, set_roles, set_order, set_state, delete, undo | entity_name; id/name |
| dialog | list, detail, validate, create, publish, update, copy, delete, undo | type 8 global only (set_state & entity-bound blocked); omit entity_name; name+solution_name+spec |
| dashboard | list (default), detail, create, update, rename, set_default, delete, undo, get_roles, set_roles | id/name; omit entity_name for global; payload.scope='system'|'personal' |
| theme | list (default), detail, create_classic, get_modern, reset_modern, apply_modern, clone, update, publish, delete, undo | id/name or webresource_name |
| view | list, detail, create, update, rename, copy, set_default, set_state, share, unshare, list_shares, share_batch, bind_control, update_control, unbind_control, delete, undo | entity_name; id/name |
| table_grid | detail (default), bind_control, update_control, unbind_control, undo | entity_name |
| chart | list, detail, create, update, rename, set_default, delete, undo | entity_name; id/name; payload.scope='system'|'personal', datadescription |
| app | list, detail (default), create, update, update_navigation, add_components, remove_components, get_roles, set_roles, get_settings, set_setting, set_settings, reset_setting, validate, delete, undo | id/name; create: solution_name+display_name |
| sitemap | list (default), detail, update, delete | id/name; update supports operations/sitemap_xml (blocks managed & unconfirmed default); delete unmanaged unreferenced non-default |
| offline_profile | list (default), detail, create, update_profile, add_entity, update_item_filter, remove_entity, assign, unassign, add_association, remove_association, publish, delete, undo | id/name; entity_name for item/association edits |
Optional read_instruction (name | sections):
- docs://instructions_for_dialogxml | sections: intent, list_detail; spec, controls, parameters, events; lookup, wizard, pcf; validate, create, publish, update_undo; diagnostics, limitations, client_example
- docs://instructions_for_formxml | sections: create_form; read_roles, set_roles; set_order; set_state; delete_form; update=operation_contract, tabs_sections, tab_section_positioning; manage_fields, manage_subgrid; controls=form_webresource, form_pcf, related_navigation; libraries_events, specialized_controls; safety=backup, rollback; checks=verify_fields, before_changes, after_changes; naming_conventions, placement_rules; structure_reference, control_classids; dashboards
- docs://instructions_for_views | sections: fetchxml_query; quick_find; custom_icons; view_pcf; set_state; delete_view; share_personal_view; view_names; description_solution; structure, layoutxml, hidden_columns; safety=auto_backup, rollback, verify_fields, after_changes
- docs://instructions_for_manage_app | sections: create_app; update_app; nav_positions, nav_examples; app_roles; app_settings; app_components, pages_bpf_wiring; golden_rules, read_before_write; in_app_notifications; theme, offline_profile
- docs://schema_tools_guide | sections: chart
XML schemas: schema://dialogxml, schema://formxml, schema://layoutxml. Command bars: manage_commanding; Custom Pages/PCF: inspect_metadata.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `entity_name` | `string | null` | No | `null` | Display/logical name. set_order: logical |
| `id` | `string | null` | No | `null` | Artifact GUID |
| `name` | `string | null` | No | `null` | Display/unique name, filter or new name |
| `solution_name` | `string | null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Use only keys for this action |
| `env` | `string | null` | No | `null` | Env ID/alias (omit=startup) |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "type": "string",
      "enum": [
        "form",
        "dialog",
        "dashboard",
        "theme",
        "view",
        "table_grid",
        "chart",
        "app",
        "sitemap",
        "offline_profile"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "list",
        "detail",
        "navigation_list",
        "get_roles",
        "set_roles",
        "set_order",
        "set_state",
        "copy",
        "delete",
        "create",
        "update",
        "rename",
        "undo",
        "set_default",
        "create_classic",
        "get_modern",
        "reset_modern",
        "apply_modern",
        "clone",
        "publish",
        "share",
        "unshare",
        "list_shares",
        "share_batch",
        "bind_control",
        "update_control",
        "unbind_control",
        "update_navigation",
        "add_components",
        "remove_components",
        "get_settings",
        "set_setting",
        "set_settings",
        "reset_setting",
        "validate",
        "add_entity",
        "remove_entity",
        "update_profile",
        "update_item_filter",
        "assign",
        "unassign",
        "add_association",
        "remove_association"
      ]
    },
    "entity_name": {
      "description": "Display/logical name. set_order: logical",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "Artifact GUID",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Display/unique name, filter or new name",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Use only keys for this action",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "form_type": {
          "type": "integer",
          "description": "form: 2 Main, 6 QV, 7 QC, 8 Dialog, 11 Card, 12 MainInt",
          "enum": [
            2,
            4,
            5,
            6,
            7,
            8,
            11,
            12
          ]
        },
        "include_formxml": {
          "type": "boolean",
          "description": "form/dashboard default true, dialog false"
        },
        "formxml": {
          "type": "string",
          "description": "form/dashboard XML"
        },
        "backup_path": {
          "type": "string",
          "description": "undo v2 or .fetchxml.xml"
        },
        "backup_path2": {
          "type": "string",
          "description": "view undo: .layoutxml.xml"
        },
        "operations": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "action": {
                "type": "string"
              }
            },
            "additionalProperties": true
          },
          "description": "form/app edit ops"
        },
        "role_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "form/app/dashboard role GUIDs"
        },
        "is_fallback": {
          "type": "boolean",
          "description": "form set_roles"
        },
        "form_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "form/app GUIDs"
        },
        "state": {
          "type": "string",
          "description": "form/view",
          "enum": [
            "active",
            "inactive"
          ]
        },
        "new_name": {
          "type": "string",
          "description": "copy/clone name"
        },
        "description": {
          "type": "string"
        },
        "is_personal_view": {
          "type": "boolean",
          "description": "view",
          "default": false
        },
        "query_type": {
          "type": [
            "string",
            "integer"
          ],
          "description": "view create/update: 0 Public (create only), 1 AdvancedFind, 2 Associated, 4 QuickFind, 64 Lookup"
        },
        "status_code": {
          "type": "integer",
          "description": "personal view set_state: 1 Active, 2 Inactive, 3 All"
        },
        "fetchxml": {
          "type": "string",
          "description": "view"
        },
        "layoutxml": {
          "type": "string",
          "description": "view LayoutXML (omit for auto)"
        },
        "cell_updates_json": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "cell_name": {
                "type": "string"
              },
              "set_attributes": {
                "type": "object",
                "properties": {
                  "width": {
                    "type": "string",
                    "description": "px"
                  },
                  "imageproviderwebresource": {
                    "type": "string"
                  },
                  "imageproviderfunctionname": {
                    "type": "string"
                  }
                },
                "additionalProperties": true
              },
              "remove_attributes": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              }
            },
            "additionalProperties": true
          },
          "description": "view: patch LayoutXML cells"
        },
        "include_layoutjson": {
          "type": "boolean",
          "description": "view layout JSON",
          "default": false
        },
        "include_view_definition": {
          "type": "boolean",
          "description": "view: false omits XML/layout",
          "default": true
        },
        "user_id": {
          "type": "string",
          "description": "view share GUID"
        },
        "team_id": {
          "type": "string",
          "description": "view share GUID"
        },
        "recipients": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "user_id": {
                "type": "string"
              },
              "team_id": {
                "type": "string"
              },
              "access_rights": {
                "type": "array",
                "items": {
                  "type": "string",
                  "enum": [
                    "Read",
                    "Write",
                    "Delete",
                    "Append",
                    "AppendTo",
                    "Assign",
                    "Share"
                  ]
                }
              },
              "replace": {
                "type": "boolean"
              }
            },
            "additionalProperties": true
          },
          "description": "view share_batch: principal entries (deduplicated)"
        },
        "user_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "view share_batch: systemuser GUIDs"
        },
        "team_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "view share_batch: team GUIDs"
        },
        "access_rights": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "Read",
              "Write",
              "Delete",
              "Append",
              "AppendTo",
              "Assign",
              "Share"
            ]
          },
          "description": "view share_batch: default ['Read']"
        },
        "replace": {
          "type": "boolean",
          "description": "view share_batch: true replaces direct rights",
          "default": false
        },
        "page": {
          "type": "integer",
          "description": "view list_shares: 1-based page",
          "default": 1,
          "minimum": 1
        },
        "publish": {
          "type": "boolean",
          "description": "false to batch publish",
          "default": true
        },
        "view_type": {
          "type": "string",
          "description": "view grid selector",
          "enum": [
            "public",
            "associated",
            "quick_find",
            "lookup",
            "advanced_find"
          ]
        },
        "custom_control_name": {
          "type": "string",
          "description": "grid PCF name"
        },
        "form_factors": {
          "type": "array",
          "items": {
            "type": "integer",
            "enum": [
              0,
              1,
              2
            ]
          },
          "description": "grid: 0 Phone, 1 Tablet, 2 Web"
        },
        "enable_dropdown_color": {
          "type": "boolean"
        },
        "enable_status_icons": {
          "type": "boolean"
        },
        "enable_type_icons": {
          "type": "boolean"
        },
        "enable_status_column": {
          "type": "boolean"
        },
        "enable_editing": {
          "type": "boolean"
        },
        "disable_child_items_editing": {
          "type": "boolean"
        },
        "enable_filtering": {
          "type": "boolean"
        },
        "enable_sorting": {
          "type": "boolean"
        },
        "enable_grouping": {
          "type": "boolean"
        },
        "enable_aggregation": {
          "type": "boolean"
        },
        "enable_column_moving": {
          "type": "boolean"
        },
        "enable_multiple_selection": {
          "type": "boolean"
        },
        "enable_range_selection": {
          "type": "boolean"
        },
        "enable_jump_bar": {
          "type": [
            "boolean",
            "string"
          ],
          "description": "bool|yes|auto|no"
        },
        "enable_pagination": {
          "type": "boolean"
        },
        "navigation_types_allowed": {
          "type": "string",
          "enum": [
            "all",
            "primaryOnly",
            "none"
          ]
        },
        "reflow_behavior": {
          "type": "string",
          "enum": [
            "Reflow",
            "GridOnly",
            "ListOnly"
          ]
        },
        "show_avatar": {
          "type": "boolean"
        },
        "show_column_names_for_list_view": {
          "type": "boolean"
        },
        "enable_banded_rows_for_list_view": {
          "type": "boolean"
        },
        "number_of_list_columns": {
          "type": "integer"
        },
        "show_footer": {
          "type": "boolean"
        },
        "show_column_headers": {
          "type": "boolean"
        },
        "date_time_format": {
          "type": "string",
          "enum": [
            "longDate",
            "shortDate",
            "shortDateTime",
            "none"
          ]
        },
        "date_only_format": {
          "type": "string",
          "enum": [
            "longDate",
            "shortDate",
            "none"
          ]
        },
        "grid_customizer_control_full_name": {
          "type": "string"
        },
        "nested_grid": {
          "type": "object",
          "properties": {
            "target_entity": {
              "type": "string"
            },
            "view_id": {
              "type": "string"
            },
            "relationship_name": {
              "type": "string"
            },
            "parent_entity_reference": {
              "type": "string"
            }
          },
          "additionalProperties": true,
          "description": "grid"
        },
        "parameters": {
          "type": "object",
          "properties": {
            "EnableDropdownColor": {
              "type": "string"
            }
          },
          "additionalProperties": true,
          "description": "grid PCF map"
        },
        "chart_type": {
          "type": "string",
          "description": "chart",
          "enum": [
            "Column",
            "Bar",
            "Line",
            "Pie",
            "Doughnut",
            "Funnel",
            "Area",
            "Bubble",
            "Radar",
            "StackedColumn",
            "StackedColumn100",
            "StackedBar",
            "StackedBar100",
            "StackedArea",
            "StackedArea100"
          ]
        },
        "group_by_column": {
          "type": "string",
          "description": "chart"
        },
        "secondary_group_by_column": {
          "type": "string",
          "description": "chart"
        },
        "date_grouping": {
          "type": "string",
          "description": "chart",
          "enum": [
            "day",
            "week",
            "month",
            "quarter",
            "year"
          ]
        },
        "top_count": {
          "type": "integer",
          "description": "chart",
          "minimum": 1
        },
        "bottom_count": {
          "type": "integer",
          "description": "chart",
          "minimum": 1
        },
        "series_colors": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "string"
          },
          "description": "chart #RRGGBB list"
        },
        "aggregate_column": {
          "type": "string",
          "description": "chart"
        },
        "aggregate_type": {
          "type": "string",
          "description": "chart",
          "enum": [
            "count",
            "countcolumn",
            "sum",
            "avg",
            "min",
            "max"
          ]
        },
        "measures": {
          "type": "string",
          "description": "chart col:agg[:label[:type]];..."
        },
        "filter": {
          "type": "string",
          "description": "chart or app get_settings"
        },
        "presentationdescription": {
          "type": "string",
          "description": "chart XML"
        },
        "datadescription": {
          "type": "string",
          "description": "chart create/update: raw datadescription XML (mutually exclusive with spec params)"
        },
        "owner_id": {
          "type": "string",
          "description": "chart (scope='personal'): owner GUID"
        },
        "validate": {
          "type": "boolean",
          "description": "chart",
          "default": true
        },
        "confirmed": {
          "type": "boolean",
          "description": "chart create",
          "default": false
        },
        "app": {
          "type": "string",
          "description": "app GUID/name"
        },
        "display_name": {
          "type": "string",
          "description": "app"
        },
        "unique_name": {
          "type": "string",
          "description": "app create"
        },
        "icon_webresource": {
          "type": "string",
          "description": "app: name/GUID/'default'"
        },
        "welcome_page_webresource": {
          "type": "string",
          "description": "app: HTML name/GUID/'none'"
        },
        "view_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs"
        },
        "dashboard_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs"
        },
        "chart_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs"
        },
        "page_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs"
        },
        "bpf_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs"
        },
        "offline_profile_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "app GUIDs/names"
        },
        "setting_name": {
          "type": "string",
          "description": "app"
        },
        "value": {
          "type": [
            "boolean",
            "integer",
            "string"
          ],
          "description": "app set_setting"
        },
        "settings": {
          "type": "object",
          "properties": {
            "AsyncOnSave": {
              "type": [
                "boolean",
                "integer",
                "string"
              ],
              "description": "Setting value"
            }
          },
          "additionalProperties": true,
          "description": "app set_settings (1-50)"
        },
        "overridable_only": {
          "type": "boolean",
          "description": "app",
          "default": true
        },
        "overridden_only": {
          "type": "boolean",
          "description": "app",
          "default": false
        },
        "include_hidden": {
          "type": "boolean",
          "description": "app",
          "default": true
        },
        "max_records": {
          "type": "integer",
          "description": "app/offline/dialog"
        },
        "include_managed": {
          "type": "boolean",
          "description": "dialog list",
          "default": true
        },
        "spec": {
          "type": "object",
          "properties": {
            "version": {
              "type": "integer",
              "description": "Dialog version",
              "enum": [
                1
              ]
            },
            "unique_name": {
              "type": "string"
            },
            "lcid": {
              "type": "integer"
            },
            "description": {
              "type": "string"
            },
            "includes": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "parameters": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "type": {
                    "type": "string"
                  },
                  "direction": {
                    "type": "string",
                    "default": "inout",
                    "enum": [
                      "in",
                      "out",
                      "inout"
                    ]
                  }
                },
                "additionalProperties": true
              }
            },
            "header": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "kind": {
                    "type": "string"
                  },
                  "id": {
                    "type": "string"
                  },
                  "label": {
                    "type": "string"
                  },
                  "required": {
                    "type": "boolean"
                  },
                  "disabled": {
                    "type": "boolean"
                  },
                  "visible": {
                    "type": "boolean"
                  }
                },
                "additionalProperties": true,
                "description": "Dialog control ({kind,id,label,...}); see docs://instructions_for_dialog controls"
              }
            },
            "tabs": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "label": {
                    "type": "string"
                  },
                  "header": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "kind": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        },
                        "label": {
                          "type": "string"
                        },
                        "required": {
                          "type": "boolean"
                        },
                        "disabled": {
                          "type": "boolean"
                        },
                        "visible": {
                          "type": "boolean"
                        }
                      },
                      "additionalProperties": true,
                      "description": "Dialog control ({kind,id,label,...}); see docs://instructions_for_dialog controls"
                    }
                  },
                  "footer": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "kind": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        },
                        "label": {
                          "type": "string"
                        },
                        "required": {
                          "type": "boolean"
                        },
                        "disabled": {
                          "type": "boolean"
                        },
                        "visible": {
                          "type": "boolean"
                        }
                      },
                      "additionalProperties": true,
                      "description": "Dialog control ({kind,id,label,...}); see docs://instructions_for_dialog controls"
                    }
                  },
                  "sections": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "name": {
                          "type": "string"
                        },
                        "label": {
                          "type": "string"
                        },
                        "controls": {
                          "type": "array",
                          "items": {
                            "type": "object",
                            "properties": {
                              "kind": {
                                "type": "string"
                              },
                              "id": {
                                "type": "string"
                              },
                              "label": {
                                "type": "string"
                              },
                              "required": {
                                "type": "boolean"
                              },
                              "disabled": {
                                "type": "boolean"
                              },
                              "visible": {
                                "type": "boolean"
                              },
                              "title": {
                                "type": "boolean"
                              },
                              "max_length": {
                                "type": "integer"
                              },
                              "rows": {
                                "type": "integer"
                              },
                              "min": {
                                "type": "number"
                              },
                              "max": {
                                "type": "number"
                              },
                              "precision": {
                                "type": "integer"
                              },
                              "format": {
                                "type": "string"
                              },
                              "default_value": {
                                "type": [
                                  "integer",
                                  "boolean"
                                ]
                              },
                              "targets": {
                                "type": "array",
                                "items": {
                                  "type": "object",
                                  "properties": {
                                    "entity": {
                                      "type": "string"
                                    },
                                    "default_view": {
                                      "type": "string"
                                    },
                                    "available_views": {
                                      "type": "array",
                                      "items": {
                                        "type": "string"
                                      }
                                    }
                                  },
                                  "additionalProperties": true
                                }
                              },
                              "disable_view_picker": {
                                "type": "boolean"
                              },
                              "disable_quick_find": {
                                "type": "boolean"
                              },
                              "disable_mru": {
                                "type": "boolean"
                              },
                              "auto_resolve": {
                                "type": "boolean"
                              },
                              "use_main_form_dialog_for_create": {
                                "type": "boolean"
                              },
                              "use_main_form_dialog_for_edit": {
                                "type": "boolean"
                              },
                              "pcf": {
                                "type": "object",
                                "properties": {
                                  "name": {
                                    "type": "string"
                                  },
                                  "factors": {
                                    "type": "array",
                                    "items": {
                                      "type": "integer"
                                    }
                                  },
                                  "config_resource": {
                                    "type": "string"
                                  },
                                  "bindings": {
                                    "type": "array",
                                    "items": {
                                      "type": "object",
                                      "properties": {
                                        "property": {
                                          "type": "string"
                                        },
                                        "target": {
                                          "type": "string"
                                        }
                                      },
                                      "additionalProperties": true
                                    }
                                  }
                                },
                                "additionalProperties": true
                              },
                              "view": {
                                "type": "object",
                                "properties": {
                                  "entity": {
                                    "type": "string"
                                  },
                                  "default_view": {
                                    "type": "string"
                                  },
                                  "available_views": {
                                    "type": "array",
                                    "items": {
                                      "type": "string"
                                    }
                                  }
                                },
                                "additionalProperties": true
                              },
                              "visualization": {
                                "type": "string"
                              },
                              "resource": {
                                "type": "string"
                              },
                              "source": {
                                "type": "object",
                                "properties": {
                                  "mode": {
                                    "type": "string"
                                  },
                                  "name": {
                                    "type": "string"
                                  },
                                  "entity": {
                                    "type": "string"
                                  },
                                  "column": {
                                    "type": "string"
                                  },
                                  "initializer": {
                                    "type": "string"
                                  },
                                  "options": {
                                    "type": "array",
                                    "items": {
                                      "type": "object",
                                      "properties": {
                                        "value": {
                                          "type": "integer"
                                        },
                                        "label": {
                                          "type": "string"
                                        }
                                      },
                                      "additionalProperties": true
                                    }
                                  }
                                },
                                "additionalProperties": true
                              }
                            },
                            "additionalProperties": true
                          }
                        }
                      },
                      "additionalProperties": true
                    }
                  }
                },
                "additionalProperties": true
              }
            },
            "footer": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "kind": {
                    "type": "string"
                  },
                  "id": {
                    "type": "string"
                  },
                  "label": {
                    "type": "string"
                  },
                  "required": {
                    "type": "boolean"
                  },
                  "disabled": {
                    "type": "boolean"
                  },
                  "visible": {
                    "type": "boolean"
                  }
                },
                "additionalProperties": true,
                "description": "Dialog control ({kind,id,label,...}); see docs://instructions_for_dialog controls"
              }
            },
            "events": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "name": {
                    "type": "string"
                  },
                  "library": {
                    "type": "string"
                  },
                  "function": {
                    "type": "string"
                  },
                  "target": {
                    "type": "string"
                  },
                  "args": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    }
                  }
                },
                "additionalProperties": true
              }
            }
          },
          "additionalProperties": true,
          "description": "Dialog v1 spec; see instructions_for_dialogxml"
        },
        "expected_version": {
          "type": "string",
          "description": "dialog version guard"
        },
        "expected_digest": {
          "type": "string",
          "description": "dialog publish digest"
        },
        "include_spec": {
          "type": "boolean",
          "description": "dialog detail",
          "default": true
        },
        "continuation_token": {
          "type": "string",
          "description": "dialog list"
        },
        "scope": {
          "type": "string",
          "description": "dashboard/chart/view: 'system' (default) or 'personal'",
          "default": "system",
          "enum": [
            "system",
            "personal"
          ]
        },
        "kind": {
          "type": "string",
          "description": "dashboard (powerbi: system list/detail read-only)",
          "default": "standard",
          "enum": [
            "standard",
            "interactive_multi",
            "interactive_single",
            "powerbi",
            "all"
          ]
        },
        "layout": {
          "type": "string",
          "description": "dashboard",
          "enum": [
            "2_column_regular",
            "3_column_regular",
            "3_column_overview",
            "4_column_overview",
            "focal_left"
          ]
        },
        "tiles": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "kind": {
                "type": "string",
                "enum": [
                  "chart",
                  "view",
                  "tile",
                  "webresource",
                  "iframe"
                ]
              },
              "label": {
                "type": "string"
              },
              "column": {
                "type": "integer",
                "description": "1-based",
                "minimum": 1
              },
              "rowspan": {
                "type": "integer"
              },
              "control_id": {
                "type": "string"
              },
              "entity": {
                "type": "string"
              },
              "view_id": {
                "type": "string"
              },
              "chart_id": {
                "type": "string"
              },
              "show_as_tile": {
                "type": "boolean",
                "default": false
              },
              "rows_per_page": {
                "type": "integer",
                "default": 10
              },
              "enable_view_picker": {
                "type": "boolean"
              },
              "enable_chart_picker": {
                "type": "boolean"
              },
              "enable_quick_find": {
                "type": "boolean",
                "default": true
              },
              "webresource": {
                "type": "string"
              },
              "url": {
                "type": "string"
              },
              "pass_parameters": {
                "type": "boolean",
                "default": false
              },
              "border": {
                "type": "boolean"
              },
              "security": {
                "type": "boolean",
                "default": true
              }
            },
            "additionalProperties": true
          },
          "description": "dashboard tiles"
        },
        "filter_by_column": {
          "type": "string",
          "description": "dashboard"
        },
        "timeframe": {
          "type": "string",
          "description": "dashboard",
          "enum": [
            "Today",
            "Yesterday",
            "ThisWeek",
            "LastWeek",
            "ThisMonth",
            "LastMonth",
            "MonthToDate",
            "ThisQuarter",
            "LastQuarter"
          ]
        },
        "webresource_name": {
          "type": "string",
          "description": "theme"
        },
        "font": {
          "type": "string",
          "description": "theme"
        },
        "colors": {
          "type": "object",
          "properties": {
            "base_palette_color": {
              "type": "string",
              "description": "Modern"
            },
            "navbar_background_color": {
              "type": "string",
              "description": "Classic"
            }
          },
          "additionalProperties": true,
          "description": "theme #RRGGBB map"
        },
        "app_unique_name": {
          "type": "string",
          "description": "theme"
        },
        "logo_id": {
          "type": "string",
          "description": "theme: logo webresource GUID"
        },
        "logo_webresource": {
          "type": "string",
          "description": "theme"
        },
        "logo_tooltip": {
          "type": "string",
          "description": "theme"
        },
        "criteria": {
          "type": "string",
          "description": "offline_profile",
          "default": "all_records",
          "enum": [
            "related_only",
            "all_records",
            "other",
            "custom_filter"
          ]
        },
        "filter_xml": {
          "type": "string",
          "description": "offline_profile FetchXML"
        },
        "item_id": {
          "type": "string",
          "description": "offline_profile update_item_filter: mobileofflineprofileitem GUID"
        },
        "allow_multiple": {
          "type": "boolean",
          "description": "offline_profile assign: allow multiple profiles (advanced mode)",
          "default": false
        },
        "relationship_name": {
          "type": "string",
          "description": "offline_profile add_association/remove_association: relationship schema name"
        },
        "target_entity": {
          "type": "string",
          "description": "offline_profile add_association: target entity logical name"
        },
        "association_name": {
          "type": "string",
          "description": "offline_profile add_association: display name"
        },
        "association_id": {
          "type": "string",
          "description": "offline_profile remove_association: mobileofflineprofileitemassociation GUID"
        },
        "is_app_aware": {
          "type": "boolean",
          "description": "sitemap list: filter app-aware vs standalone"
        },
        "include_xml": {
          "type": "boolean",
          "description": "sitemap detail: include sitemapxml",
          "default": true
        },
        "sitemap_xml": {
          "type": "string",
          "description": "sitemap update: raw SiteMap XML (DTD/XXE blocked)"
        },
        "confirm_default_sitemap": {
          "type": "boolean",
          "description": "sitemap update: explicit confirmation for suspected org default SiteMap",
          "default": false
        },
        "dry_run": {
          "type": "boolean",
          "description": "sitemap update: preview without writes",
          "default": false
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

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `dialogxml_schema` | `schema://dialogxml` | `application/xml` | Structural XSD reference for native Dataverse dialog (systemform type 8) XML. |
| `formxml_schema` | `schema://formxml` | `application/xml` | Optional FormXML XSD reference for advanced form XML edge cases (standard edits use JSON operations). |
| `layoutxml_schema` | `schema://layoutxml` | `application/xml` | Optional LayoutXML XSD reference when authoring custom view `payload.layoutxml`. |

## When To Use

- Inspect, create, update, copy, rename, reorder, assign security roles, activate/deactivate, delete, or undo Dataverse entity forms (`resource: "form"`) and standard/interactive dashboards (`resource: "dashboard"`).
- Inspect, create, update, copy, rename, share/unshare, bind/unbind PCF grid controls, delete, or undo system and personal views (`resource: "view"`), and manage system charts (`resource: "chart"`).
- Manage Model-Driven Apps, SiteMap navigation, app components, roles, settings, and validation (`resource: "app"`), classic/modern UI themes (`resource: "theme"`), and Mobile Offline Profiles (`resource: "offline_profile"`).

## Notes

- All seven UI resources automatically create Envelope v2 backups before destructive/mutating operations and support `action: "undo"` via `payload.backup_path` (plus `payload.backup_path2` for paired view `.fetchxml.xml` + `.layoutxml.xml` update backups).
- System Dashboards use `resource: "dashboard"` (not `resource: "form"` with `form_type: 0`); Power BI dashboards are not supported.
- Command bars are managed separately by `manage_commanding`, not `manage_ui`.
- Destructive deletes and offline-profile `remove_entity` require interactive MCP Elicitation confirmation; dry-run mode blocks mutations.
- Optional instruction guides via `read_instruction`: `docs://instructions_for_formxml`, `docs://instructions_for_views`, `docs://instructions_for_manage_app`, and `docs://schema_tools_guide` (`chart`).
- Replaces the former standalone tools `manage_form`, `manage_view`, `manage_chart`, and `manage_app` (and adds `dashboard`, `theme`, and `offline_profile`).

## Example

```json
{
  "resource": "form",
  "action": "list",
  "entity_name": "account",
  "payload": {
    "form_type": 2,
    "include_formxml": false
  }
}
```

## Output

Returns a structured JSON object tailored to the selected UI resource and action (artifact lists, FormXML/FetchXML/LayoutXML/SiteMap details, validation reports, role/setting assignments, and saved backup paths) prefixed with `[Success]`, `[DryRun]`, or `[Error]`.

## Prompt Examples

- "Use `manage_ui` (`resource='form'`) to add the `contoso_tier` field and bind a PCF control on the `Account` Main Form."
- "Create a new system view `Active Gold Accounts` on `account` with `manage_ui` (`resource='view'`) and publish it."
- "Add the `contoso_ticket` table and a navigation SubArea to my `ContosoHub` Model-Driven App using `manage_ui` (`resource='app'`)."

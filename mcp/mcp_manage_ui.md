## Summary

| Field | Value |
|---|---|
| Tool name | `manage_ui` |
| MCP title | `Manage Dataverse forms, dashboards, themes, views, charts, model-driven apps, and offline profiles` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageUiTool.cs` |
| Estimated token count | `~3603 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage model-driven app UI artifacts. Select a resource and its action.

| Resource | Top-level parameters by action |
| --- | --- |
| form | Use entity_name for table forms and set_order. Use id alone for roles, set_state and delete. Copy uses id and payload.new_name. Detail accepts id or name. |
| dashboard | Use name for create, id or name for detail, and id for other item actions. Rename also takes the new name. Interactive single-table create requires entity_name. |
| theme | Use id or name for existing classic themes. apply_modern uses payload.webresource_name and may use solution_name. |
| view | Use entity_name for list, create and standard editing. Create also takes name. Use id for copy, delete, sharing and grid binding. Detail accepts id or name. |
| chart | Use entity_name for list and create, plus name for create. Detail can select by id or name. Delete requires id. |
| app | List can filter by name. Create takes solution_name and payload.display_name. Existing apps use id (GUID) or name. Component actions may also require entity_name. |
| offline_profile | Use id or name for an existing profile. add_entity and remove_entity also require entity_name. |

Optional read_instruction (name | sections):
- docs://instructions_for_formxml | sections: create=create_form; roles=read_roles, set_roles; order=set_order; state=set_state; delete=delete_form; update=operation_contract, tabs_sections, tab_section_positioning, manage_fields, manage_subgrid, form_webresource, form_pcf, related_navigation, libraries_events, specialized_controls; safety=backup, rollback, verify_fields, before_changes, after_changes; conventions=naming_conventions, placement_rules; reference=structure_reference, control_classids; dashboards
- docs://instructions_for_views | sections: query=fetchxml_query; quick_find; icons=custom_icons; pcf=view_pcf; state=set_state; delete=delete_view; share=share_personal_view; names=view_names; description_solution; structure, layoutxml, hidden_columns; safety=auto_backup, rollback, verify_fields, after_changes
- docs://instructions_for_manage_app | sections: create=create_app; update=update_app; nav=nav_positions, nav_examples; roles=app_roles; settings=app_settings; add_components=app_components, pages_bpf_wiring; golden_rules, read_before_write; notifications=in_app_notifications
- docs://schema_tools_guide | sections: chart
XML schemas via resources/read: schema://formxml, schema://layoutxml, schema://sitemapxml. Use manage_commanding for command bars.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'form', 'dashboard', 'theme', 'view', 'chart', 'app', or 'offline_profile'. |
| `action` | `string` | No | - | Actions by resource<br>- form — list, detail, navigation_list, get_roles, set_roles, set_order, set_state, copy, delete, create, update, rename, undo<br>- dashboard — list (default), detail, create, update, rename, set_default, delete, undo<br>- theme — list (default), detail, apply_modern, clone, update, publish, delete, undo<br>- view — list, detail, create, update, rename, copy, set_default, set_state, delete, share, unshare, bind_control, update_control, unbind_control, undo<br>- chart — list, detail, create, update, rename, set_default, delete, undo<br>- app — list, detail (default), create, update, update_navigation, add_components, remove_components, get_roles, set_roles, get_settings, set_setting, validate, undo, delete<br>- offline_profile — list (default), detail, add_entity, remove_entity, publish, delete, undo |
| `entity_name` | `string, null` | No | `null` | Table display or logical name. Use the logical name for form set_order. |
| `id` | `string, null` | No | `null` | GUID of the existing UI artifact. |
| `name` | `string, null` | No | `null` | Artifact display or unique name, list filter, or new name for create and rename where supported. |
| `solution_name` | `string, null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Options for the selected resource and action. Keys from other actions may be rejected. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'form', 'dashboard', 'theme', 'view', 'chart', 'app', or 'offline_profile'.",
      "type": "string",
      "enum": [
        "form",
        "dashboard",
        "theme",
        "view",
        "chart",
        "app",
        "offline_profile"
      ]
    },
    "action": {
      "description": "Actions by resource\n- form — list, detail, navigation_list, get_roles, set_roles, set_order, set_state, copy, delete, create, update, rename, undo\n- dashboard — list (default), detail, create, update, rename, set_default, delete, undo\n- theme — list (default), detail, apply_modern, clone, update, publish, delete, undo\n- view — list, detail, create, update, rename, copy, set_default, set_state, delete, share, unshare, bind_control, update_control, unbind_control, undo\n- chart — list, detail, create, update, rename, set_default, delete, undo\n- app — list, detail (default), create, update, update_navigation, add_components, remove_components, get_roles, set_roles, get_settings, set_setting, validate, undo, delete\n- offline_profile — list (default), detail, add_entity, remove_entity, publish, delete, undo",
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
        "apply_modern",
        "clone",
        "publish",
        "share",
        "unshare",
        "bind_control",
        "update_control",
        "unbind_control",
        "update_navigation",
        "add_components",
        "remove_components",
        "get_settings",
        "set_setting",
        "validate",
        "add_entity",
        "remove_entity"
      ]
    },
    "entity_name": {
      "description": "Table display or logical name. Use the logical name for form set_order.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "id": {
      "description": "GUID of the existing UI artifact.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "name": {
      "description": "Artifact display or unique name, list filter, or new name for create and rename where supported.",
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
      "description": "Options for the selected resource and action. Keys from other actions may be rejected.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "form_type": {
          "type": "integer",
          "description": "form. 2 Main, 6 Quick View, 7 Quick Create, or 11 Card. Use dashboard for dashboards."
        },
        "include_formxml": {
          "type": "boolean",
          "description": "form or dashboard. Include raw FormXML. Typically true for detail and false for list."
        },
        "formxml": {
          "type": "string",
          "description": "form or dashboard. Inline FormXML."
        },
        "backup_path": {
          "type": "string",
          "description": "undo. Path to the Envelope v2 backup file (or .fetchxml.xml for view update pair)."
        },
        "backup_path2": {
          "type": "string",
          "description": "view undo (update pair only). Path to the paired .layoutxml.xml backup file."
        },
        "operations": {
          "type": [
            "array",
            "string"
          ],
          "description": "form or app. Structured edit operations. See the corresponding instructions.",
          "items": {
            "type": "object",
            "description": "Operation parameters depend on the action.",
            "properties": {
              "action": {
                "type": "string",
                "description": "Operation to perform."
              }
            },
            "additionalProperties": true
          }
        },
        "role_ids": {
          "type": "array",
          "description": "form or app set_roles. Desired role GUIDs. An empty form array selects Everyone.",
          "items": {
            "type": "string"
          }
        },
        "is_fallback": {
          "type": "boolean",
          "description": "form set_roles. Set whether the form is available as a fallback."
        },
        "form_ids": {
          "type": "array",
          "description": "form set_order or app components. Form GUIDs, ordered for set_order.",
          "items": {
            "type": "string"
          }
        },
        "state": {
          "type": "string",
          "description": "form or view set_state. Use active or inactive."
        },
        "new_name": {
          "type": "string",
          "description": "form or view copy, or theme clone. Name of the new artifact."
        },
        "description": {
          "type": "string",
          "description": "Description of the UI artifact."
        },
        "is_personal_view": {
          "type": "boolean",
          "description": "view. Use a personal view instead of a system view.",
          "default": false
        },
        "fetchxml": {
          "type": "string",
          "description": "view. FetchXML defining the data query."
        },
        "layoutxml": {
          "type": "string",
          "description": "view. LayoutXML (read/update). For undo, use backup_path + backup_path2."
        },
        "cell_updates_json": {
          "type": [
            "array",
            "string"
          ],
          "description": "view update. Patch cells in an existing or regenerated LayoutXML grid.",
          "items": {
            "type": "object",
            "description": "Layout cell patch.",
            "properties": {
              "cell_name": {
                "type": "string",
                "description": "Name of the cell to patch."
              },
              "set_attributes": {
                "type": "object",
                "description": "Attributes to set.",
                "properties": {
                  "width": {
                    "type": "string",
                    "description": "Example width in pixels, encoded as XML attribute text."
                  },
                  "imageproviderwebresource": {
                    "type": "string",
                    "description": "Icon provider web resource."
                  },
                  "imageproviderfunctionname": {
                    "type": "string",
                    "description": "Icon provider function."
                  }
                },
                "additionalProperties": true
              },
              "remove_attributes": {
                "type": "array",
                "description": "Attribute names to remove.",
                "items": {
                  "type": "string"
                }
              }
            },
            "additionalProperties": true
          }
        },
        "include_layoutjson": {
          "type": "boolean",
          "description": "view. Include the layout as JSON.",
          "default": false
        },
        "user_id": {
          "type": "string",
          "description": "view share or unshare. User GUID. Provide one principal."
        },
        "team_id": {
          "type": "string",
          "description": "view share or unshare. Team GUID. Provide one principal."
        },
        "publish": {
          "type": "boolean",
          "description": "view or chart. Publish the customization when the action supports it.",
          "default": true
        },
        "custom_control_name": {
          "type": "string",
          "description": "view grid binding. PCF control name."
        },
        "form_factors": {
          "type": "array",
          "description": "view grid binding. Device codes 0 Phone, 1 Tablet, 2 Web.",
          "items": {
            "type": "integer"
          }
        },
        "enable_editing": {
          "type": "boolean",
          "description": "view grid binding. Enable inline editing."
        },
        "enable_filtering": {
          "type": "boolean",
          "description": "view grid binding. Enable filtering."
        },
        "enable_grouping": {
          "type": "boolean",
          "description": "view grid binding. Enable grouping."
        },
        "enable_aggregation": {
          "type": "boolean",
          "description": "view grid binding. Enable aggregation."
        },
        "enable_jump_bar": {
          "type": "boolean",
          "description": "view grid binding. Enable the jump bar."
        },
        "nested_grid": {
          "type": "object",
          "description": "view grid binding. Nested grid configuration.",
          "properties": {
            "target_entity": {
              "type": "string",
              "description": "Related table logical name."
            },
            "view_id": {
              "type": "string",
              "description": "Nested view GUID."
            },
            "relationship_name": {
              "type": "string",
              "description": "Relationship schema name."
            }
          },
          "additionalProperties": true
        },
        "parameters": {
          "type": "object",
          "description": "view grid binding. Additional PCF parameter names and string values.",
          "properties": {
            "EnableEditing": {
              "type": "string",
              "description": "Example Power Apps grid parameter."
            }
          },
          "additionalProperties": true
        },
        "chart_type": {
          "type": "string",
          "description": "chart. Series type such as column, bar, or pie."
        },
        "group_by_column": {
          "type": "string",
          "description": "chart. Logical name of the grouping column."
        },
        "aggregate_column": {
          "type": "string",
          "description": "chart. Logical name of the aggregate column."
        },
        "aggregate_type": {
          "type": "string",
          "description": "chart. Aggregation such as count, sum, avg, min, or max."
        },
        "measures": {
          "type": "string",
          "description": "chart. Semicolon-separated column:aggregate_type[:label] definitions."
        },
        "filter": {
          "type": "string",
          "description": "chart. FetchXML filter."
        },
        "presentationdescription": {
          "type": "string",
          "description": "chart. Presentation XML override (create/update). For undo, use backup_path."
        },
        "validate": {
          "type": "boolean",
          "description": "chart. Validate the chart before writing.",
          "default": true
        },
        "confirmed": {
          "type": "boolean",
          "description": "chart create. Confirm the planned write.",
          "default": false
        },
        "app_name": {
          "type": "string",
          "description": "app list. Legacy app name filter. Use top-level name."
        },
        "display_name": {
          "type": "string",
          "description": "app create or update. Display name."
        },
        "unique_name": {
          "type": "string",
          "description": "app create. Unique name."
        },
        "icon_webresource": {
          "type": "string",
          "description": "app. Icon web resource name."
        },
        "view_ids": {
          "type": "array",
          "description": "app components. View GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "dashboard_ids": {
          "type": "array",
          "description": "app components. Dashboard GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "chart_ids": {
          "type": "array",
          "description": "app components. Chart GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "page_ids": {
          "type": "array",
          "description": "app components. Custom page GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "bpf_ids": {
          "type": "array",
          "description": "app components. Business process flow GUIDs.",
          "items": {
            "type": "string"
          }
        },
        "setting_name": {
          "type": "string",
          "description": "app settings. Setting unique name."
        },
        "value": {
          "type": [
            "boolean",
            "integer",
            "string"
          ],
          "description": "app set_setting. JSON value matching the setting type."
        },
        "max_records": {
          "type": "integer",
          "description": "app or offline_profile. Limit results. Default 100 for apps and 50 for offline profiles."
        },
        "kind": {
          "type": "string",
          "description": "dashboard. standard, interactive_multi, interactive_single, or all for list.",
          "default": "standard"
        },
        "layout": {
          "type": "string",
          "description": "dashboard. Layout preset for the tile builder."
        },
        "tiles": {
          "type": "array",
          "description": "dashboard. Tiles for the dashboard layout.",
          "items": {
            "type": "object",
            "description": "Dashboard tile.",
            "properties": {
              "kind": {
                "type": "string",
                "description": "Use chart, view, webresource, or iframe."
              },
              "label": {
                "type": "string",
                "description": "Tile label."
              },
              "column": {
                "type": "integer",
                "description": "Layout column index."
              },
              "rowspan": {
                "type": "integer",
                "description": "Number of rows to span."
              },
              "control_id": {
                "type": "string",
                "description": "Control identifier."
              },
              "entity": {
                "type": "string",
                "description": "Chart or view table logical name."
              },
              "view_id": {
                "type": "string",
                "description": "Chart or view GUID for the backing view."
              },
              "chart_id": {
                "type": "string",
                "description": "Chart GUID."
              },
              "rows_per_page": {
                "type": "integer",
                "description": "Number of rows to display in a view.",
                "default": 10
              },
              "enable_view_picker": {
                "type": "boolean",
                "description": "Show the view picker.",
                "default": true
              },
              "enable_quick_find": {
                "type": "boolean",
                "description": "Enable Quick Find for a view.",
                "default": true
              },
              "webresource": {
                "type": "string",
                "description": "Web resource name or path."
              },
              "url": {
                "type": "string",
                "description": "URL for an iframe."
              },
              "pass_parameters": {
                "type": "boolean",
                "description": "Pass parameters to the web resource or iframe.",
                "default": false
              },
              "border": {
                "type": "boolean",
                "description": "Show the tile border."
              },
              "security": {
                "type": "boolean",
                "description": "Restrict iframe scripting.",
                "default": true
              }
            },
            "additionalProperties": true
          }
        },
        "filter_by_column": {
          "type": "string",
          "description": "dashboard. Logical name of the interactive filter column."
        },
        "timeframe": {
          "type": "string",
          "description": "dashboard. Interactive dashboard timeframe."
        },
        "webresource_name": {
          "type": "string",
          "description": "theme apply_modern. Custom theme XML web resource name."
        },
        "base_palette_color": {
          "type": "string",
          "description": "theme apply_modern. Base palette color."
        },
        "font": {
          "type": "string",
          "description": "theme apply_modern. Font family."
        },
        "background": {
          "type": "string",
          "description": "theme apply_modern. Default background color."
        },
        "foreground": {
          "type": "string",
          "description": "theme apply_modern. Default foreground color."
        },
        "background_hover": {
          "type": "string",
          "description": "theme apply_modern. Background color on hover."
        },
        "foreground_hover": {
          "type": "string",
          "description": "theme apply_modern. Foreground color on hover."
        },
        "background_pressed": {
          "type": "string",
          "description": "theme apply_modern. Background color when pressed."
        },
        "foreground_pressed": {
          "type": "string",
          "description": "theme apply_modern. Foreground color when pressed."
        },
        "background_selected": {
          "type": "string",
          "description": "theme apply_modern. Selected background color."
        },
        "foreground_selected": {
          "type": "string",
          "description": "theme apply_modern. Selected foreground color."
        },
        "app_unique_name": {
          "type": "string",
          "description": "theme apply_modern. Target app unique name."
        },
        "logo_webresource": {
          "type": "string",
          "description": "classic theme. Logo web resource name."
        },
        "logo_tooltip": {
          "type": "string",
          "description": "classic theme. Logo tooltip."
        },
        "navbar_background_color": {
          "type": "string",
          "description": "classic theme. Navigation bar background color."
        },
        "navbar_shelf_color": {
          "type": "string",
          "description": "classic theme. Navigation shelf color."
        },
        "main_color": {
          "type": "string",
          "description": "classic theme. Main color."
        },
        "accent_color": {
          "type": "string",
          "description": "classic theme. Accent color."
        },
        "global_link_color": {
          "type": "string",
          "description": "classic theme. Global link color."
        },
        "header_color": {
          "type": "string",
          "description": "classic theme. Header color."
        },
        "page_header_background_color": {
          "type": "string",
          "description": "classic theme. Page header background color."
        },
        "panel_header_background_color": {
          "type": "string",
          "description": "classic theme. Panel header background color."
        },
        "hover_link_effect": {
          "type": "string",
          "description": "classic theme. Hover link color."
        },
        "selected_link_effect": {
          "type": "string",
          "description": "classic theme. Selected link color."
        },
        "process_control_color": {
          "type": "string",
          "description": "classic theme. Process control color."
        },
        "default_entity_color": {
          "type": "string",
          "description": "classic theme. Default system table color."
        },
        "default_custom_entity_color": {
          "type": "string",
          "description": "classic theme. Default custom table color."
        },
        "control_border": {
          "type": "string",
          "description": "classic theme. Control border color."
        },
        "control_shade": {
          "type": "string",
          "description": "classic theme. Control shade color."
        },
        "background_color": {
          "type": "string",
          "description": "classic theme. Background color."
        },
        "criteria": {
          "type": [
            "string",
            "integer"
          ],
          "description": "offline_profile add_entity. Record download criterion."
        },
        "filter_xml": {
          "type": "string",
          "description": "offline_profile. FetchXML for the custom filter criterion."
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
| `formxml_schema` | `schema://formxml` | `application/xml` | Listed in tool description — read via `resources/read` before creating or modifying FormXML (`resource='form'`). |
| `layoutxml_schema` | `schema://layoutxml` | `application/xml` | Listed in tool description — read via `resources/read` before creating or modifying view LayoutXML (`resource='view'`). |
| `sitemapxml_schema` | `schema://sitemapxml` | `text/markdown` | Listed in tool description — read via `resources/read` before modifying Model-Driven App SiteMap navigation (`resource='app'`). |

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

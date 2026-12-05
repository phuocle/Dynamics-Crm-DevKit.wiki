## Summary

| Field | Value |
|---|---|
| Tool name | `manage_ui` |
| MCP title | Manage Dataverse forms, views, charts, and model-driven apps |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageUiTool.cs` |
| Estimated token count | ~4190 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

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
| `action` | `string` | No | - | Actions by resource<br>- form — list, detail, navigation_list, get_roles, set_roles, set_order, set_state, copy, delete, create, update, rename, undo<br>- dashboard — list (default), detail, create, update, rename, set_default, delete, undo<br>- theme — list (default), detail, apply_modern, clone, update, publish, delete<br>- view — list, detail, create, update, rename, copy, set_default, set_state, delete, share, unshare, bind_control, update_control, unbind_control, undo<br>- chart — list, detail, create, update, rename, set_default, delete, undo<br>- app — list, detail (default), create, update, update_navigation, add_components, remove_components, get_roles, set_roles, get_settings, set_setting, validate, undo<br>- offline_profile — list (default), detail, add_entity, remove_entity, publish |
| `entity_name` | `string \| null` | No | `null` | Table display or logical name. Use the logical name for form set_order. |
| `id` | `string \| null` | No | `null` | GUID of the existing UI artifact. |
| `name` | `string \| null` | No | `null` | Artifact display or unique name, list filter, or new name for create and rename where supported. |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name. |
| `payload` | `object` | No | - | Options for the selected resource and action. Keys from other actions may be rejected. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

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
      "description": "Actions by resource\n- form — list, detail, navigation_list, get_roles, set_roles, set_order, set_state, copy, delete, create, update, rename, undo\n- dashboard — list (default), detail, create, update, rename, set_default, delete, undo\n- theme — list (default), detail, apply_modern, clone, update, publish, delete\n- view — list, detail, create, update, rename, copy, set_default, set_state, delete, share, unshare, bind_control, update_control, unbind_control, undo\n- chart — list, detail, create, update, rename, set_default, delete, undo\n- app — list, detail (default), create, update, update_navigation, add_components, remove_components, get_roles, set_roles, get_settings, set_setting, validate, undo\n- offline_profile — list (default), detail, add_entity, remove_entity, publish",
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
          "description": "form or dashboard. Inline FormXML or a backup file path where supported."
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
          "description": "view undo. LayoutXML backup file path."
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
          "description": "chart. Presentation XML or backup path where supported."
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
          "description": "dashboard. standard, interactive_multi, interactive_single, powerbi, or all for list.",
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
        "powerbi_group_id": {
          "type": "string",
          "description": "dashboard. Power BI workspace GUID."
        },
        "powerbi_dashboard_id": {
          "type": "string",
          "description": "dashboard. Power BI dashboard GUID."
        },
        "embed_url": {
          "type": "string",
          "description": "dashboard. Power BI embed URL."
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
| `formxml_schema` | `schema://formxml` | `application/xml` | Referenced by tool metadata. Returns the XML schema defining the structure of Dataverse forms. FormType is the root element. Structure: form > tabs > tab > columns > column > sections > section > rows > row > cell > control. Read this schema before creating or modifying FormXML. |
| `layoutxml_schema` | `schema://layoutxml` | `application/xml` | Referenced by tool metadata. Returns the XML schema defining the column layout of Dataverse views. Structure: grid > row > cell (with name and width attributes). Read this schema before creating or modifying view column layouts. |
| `sitemapxml_schema` | `schema://sitemapxml` | `text/markdown` | Referenced by tool metadata. Returns XML schemas and instructions for Dataverse sitemap (app navigation). Includes SiteMap.xsd, SiteMapType.xsd, and generation rules with examples. |

## When To Use

Inspect and customize forms, views, charts, dashboards, themes, model-driven apps, and mobile offline profiles.

## Notes

- Use payload.operations for form updates and app navigation changes. For a form or view copy use id and payload.new_name.
- Inspect PCF controls with inspect_metadata. Bind form controls through form operations and view controls through bind_control, update_control or unbind_control.
- Form, view, dashboard, chart and classic theme deletion, and offline profile remove_entity follow the Elicitation policy.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.
- Instruction guide sections are indexed at the end of the tool description and read with `read_instruction`; both `name` and `section` are required, and the `docs://` guides are not MCP resources.

## Example

```json
{
  "resource": "form",
  "action": "list",
  "entity_name": "account"
}
```

```json
{
  "resource": "app",
  "action": "detail",
  "name": "Sales Hub"
}
```

```json
{
  "resource": "offline_profile",
  "action": "list"
}
```

## Output

Returns resource-specific UI records or action details such as IDs, changes, publish results, and backup paths where supported.

## Prompt Examples

- "List the Account main forms."
- "Inspect the navigation for Sales Hub."
- "List mobile offline profiles in UAT."

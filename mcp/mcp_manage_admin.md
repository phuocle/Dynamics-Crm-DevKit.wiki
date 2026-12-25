## Summary

| Field | Value |
|---|---|
| Tool name | `manage_admin` |
| MCP title | `Manage roles, field security, env vars/settings, user settings, publishers, solutions, connection refs, audit, cleanup, teams, search index, and publishing` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAdminTool.cs` |
| Estimated token count | `~4259 tokens (tools/list tool JSON, o200k_base, measured 2026-12-25)` |
| Last verified | `2026-12-25` |

## MCP Tool Description (Exact)

```text
Dataverse security, env vars/settings, user settings, solutions, audit, search index and publishing.
- role: list | detail | user | effective_privileges | compare | list_members | list_bu_roles | get_misc_privileges | set_misc_privileges | assign | unassign | create | update | delete | copy | undo
- user: list (default) | detail | provision_app_user | enable | disable | move | reassign
- business_unit: list (default) | detail | create | update | set_parent | enable | disable | delete
- retention_policy: list (default) | detail | validate | create | update | suspend | resume | delete | status
- field_security: list (default) | detail | create | update | copy | set_permissions | remove_permissions | assign | unassign | effective_permissions | delete | undo
- masking_rule: list (default) | detail | create | update | delete | test | bind | unbind | list_bindings | undo
- env_var: list | detail | create | update | delete | clear | undo | export_batch | validate_batch | apply_batch
- env_setting: list (default) | detail | set | reset_override | list_definitions | undo
- currency: list (default) | detail | create | update | set_rate
- service_endpoint: list (default) | detail | check_steps | register | update | unregister
- sharepoint_site, document_location: list (default) | detail | validate | create | update | delete
- user_setting: detail (default), set, copy, compare, list_timezones/currencies/languages/locales, bulk_set/copy/compare, export/import, list/apply/save/delete_preset, reset_regional, preview, list_targets, validate, prepare/apply/resume_batch, batch_status/detail, history, undo (use prepare_batch for all_users or over 100 users)
- publisher: list (default) | detail | create | update | delete | undo
- solution: list (default) | detail | create | update | add_component | remove_component | export | import | validate_settings | history | import_log | export_translation | validate_translation | import_translation | update_labels | clone_patch | clone_solution | preflight_upgrade | apply_upgrade | stage_and_upgrade | uninstall | delete | undo | remove_active_layer
- connection_ref: list (default) | detail | create | update | bind | unbind | delete | undo
- audit: status (default) | set_org | set_table | set_column | set_retention | list_partitions | delete_record_history | purge_logs
- diagnostics: cleanup (preview by default) | cancel_job | pause_job | resume_job | retry_job | list_schedules | create_schedule | cancel_schedule
- team: list | detail | list_members | create | update | delete | add_members | remove_members
- queue: list (default) | detail | create | update | delete | list_members | add_member | remove_member
- connection_role: list (default) | detail | create | update | delete | associate_roles | disassociate_roles
- hierarchy: list_positions (default) | detail_position | create_position | update_position | delete_position | assign_position | inspect_model | configure_model
- search_index: status (default) | search_status | reindex (read-only guard; no public API) | set_org | set_table | set_find_columns
- publish: publish (default; PublishXml or PublishAll if no targets)
Optional read_instruction (name | sections):
- docs://instructions_for_manage_admin | sections: role, user, business_unit, retention_policy; field_security, masking_rule, env_var; env_settings, env_apps_teams_ai; env_orgdb, env_overrides, env_mcp_clients; currency, service_endpoint, sharepoint; user_setting, user_setting_regional, user_setting_bulk, user_setting_profiles; user_setting_batches; publisher, connection_ref; solution_lifecycle; remove_active_layer; audit, diagnostics; team, search_index, publish
Identity: get_context(action='whoami'). Async publish: inspect_diagnostics(resource='system_jobs').
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | - |
| `action` | `string` | No | - | - |
| `target` | `string | null` | No | `null` | Target GUID/name/key (role, solution, publisher, profile, user, env_var, env_setting, table, or publish entity CSV) |
| `entity_name` | `string | null` | No | `null` | Table filter for role/audit/search_index or publish fallback |
| `solution_name` | `string | null` | No | `null` | Unmanaged solution name |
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
        "role",
        "user",
        "business_unit",
        "retention_policy",
        "field_security",
        "masking_rule",
        "env_var",
        "env_setting",
        "currency",
        "service_endpoint",
        "sharepoint_site",
        "document_location",
        "user_setting",
        "publisher",
        "solution",
        "connection_ref",
        "connection_role",
        "audit",
        "diagnostics",
        "team",
        "queue",
        "hierarchy",
        "search_index",
        "publish"
      ]
    },
    "action": {
      "type": "string",
      "enum": [
        "list",
        "detail",
        "create",
        "update",
        "set_permissions",
        "assign",
        "unassign",
        "user",
        "effective_privileges",
        "compare",
        "list_bu_roles",
        "get_misc_privileges",
        "set_misc_privileges",
        "provision_app_user",
        "enable",
        "disable",
        "move",
        "reassign",
        "set_parent",
        "suspend",
        "resume",
        "delete",
        "copy",
        "undo",
        "clear",
        "set",
        "reset_override",
        "set_rate",
        "check_steps",
        "register",
        "unregister",
        "list_definitions",
        "list_timezones",
        "list_currencies",
        "list_languages",
        "list_locales",
        "export",
        "bulk_set",
        "bulk_copy",
        "list_presets",
        "apply_preset",
        "save_preset",
        "delete_preset",
        "reset_regional",
        "preview",
        "list_targets",
        "bulk_compare",
        "validate",
        "prepare_batch",
        "apply_batch",
        "batch_status",
        "resume_batch",
        "history",
        "batch_detail",
        "import",
        "clone_patch",
        "clone_solution",
        "preflight_upgrade",
        "apply_upgrade",
        "stage_and_upgrade",
        "uninstall",
        "import_log",
        "validate_settings",
        "export_translation",
        "validate_translation",
        "import_translation",
        "update_labels",
        "add_component",
        "remove_component",
        "remove_active_layer",
        "bind",
        "unbind",
        "assign_column",
        "unassign_column",
        "list_bindings",
        "test",
        "status",
        "remove_permissions",
        "effective_permissions",
        "export_batch",
        "validate_batch",
        "set_org",
        "set_table",
        "set_column",
        "set_retention",
        "list_partitions",
        "delete_record_history",
        "purge_logs",
        "cleanup",
        "cancel_job",
        "pause_job",
        "resume_job",
        "retry_job",
        "list_schedules",
        "create_schedule",
        "cancel_schedule",
        "list_members",
        "add_members",
        "remove_members",
        "add_member",
        "remove_member",
        "associate_roles",
        "disassociate_roles",
        "list_positions",
        "detail_position",
        "create_position",
        "update_position",
        "delete_position",
        "assign_position",
        "inspect_model",
        "configure_model",
        "search_status",
        "reindex",
        "set_find_columns",
        "publish"
      ]
    },
    "target": {
      "description": "Target GUID/name/key (role, solution, publisher, profile, user, env_var, env_setting, table, or publish entity CSV)",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "Table filter for role/audit/search_index or publish fallback",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution name",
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
        "role_id": {
          "type": "string"
        },
        "role_scope": {
          "type": "string",
          "enum": [
            "exact",
            "role_family"
          ]
        },
        "role_membership": {
          "type": "string",
          "enum": [
            "direct",
            "team",
            "effective"
          ]
        },
        "fetch_xml": {
          "type": "string"
        },
        "all_users": {
          "type": "boolean",
          "description": "use prepare_batch"
        },
        "exclude_self": {
          "type": "boolean"
        },
        "exclude_admins": {
          "type": "boolean"
        },
        "exclude_user_ids": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "include_excluded": {
          "type": "boolean"
        },
        "include_reason": {
          "type": "boolean"
        },
        "page": {
          "type": "integer"
        },
        "days": {
          "type": "integer"
        },
        "checks": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "timezone",
              "language",
              "currency",
              "regional",
              "number",
              "display",
              "calendar",
              "identity",
              "email",
              "effective"
            ]
          }
        },
        "plan_path": {
          "type": "string"
        },
        "batch_id": {
          "type": "string"
        },
        "targets": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "operation": {
          "type": "string",
          "enum": [
            "set",
            "copy",
            "bulk_set",
            "bulk_copy",
            "import",
            "apply_preset",
            "reset_regional",
            "undo"
          ]
        },
        "locale_id": {
          "type": "integer"
        },
        "preset": {
          "type": "string"
        },
        "profile": {
          "type": "string"
        },
        "user_mapping": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "profile": {
                "type": "string"
              },
              "target": {
                "type": "string"
              }
            },
            "additionalProperties": true
          }
        },
        "continue_on_error": {
          "type": "boolean",
          "default": false
        },
        "max_parallelism": {
          "type": "integer",
          "description": "role batch 1-8",
          "default": 1
        },
        "include_identity": {
          "type": "boolean",
          "default": false
        },
        "overwrite": {
          "type": "boolean",
          "default": false
        },
        "overrides": {
          "type": "object",
          "properties": {
            "time_zone": {
              "type": [
                "string",
                "integer"
              ],
              "description": "Zone code/name/offset"
            }
          },
          "additionalProperties": true,
          "description": "apply_preset overrides (no Send As)",
          "minProperties": 1
        },
        "source_user": {
          "type": "string"
        },
        "groups": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "timezone",
              "regional",
              "language",
              "number",
              "currency",
              "calendar",
              "display"
            ]
          }
        },
        "setting_names": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "value": {
          "description": "env_var/env_setting/user_setting"
        },
        "settings": {
          "type": "object",
          "properties": {
            "time_zone": {
              "type": [
                "string",
                "integer"
              ],
              "description": "Zone code/name/offset"
            }
          },
          "additionalProperties": true,
          "description": "user_setting map (not with setting/value; see detail)",
          "minProperties": 1
        },
        "setting": {
          "type": "string"
        },
        "sync_date_separator": {
          "type": "boolean"
        },
        "filter": {
          "type": "string"
        },
        "privileges": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "entity": {
                "type": "string"
              },
              "right": {
                "type": "string",
                "enum": [
                  "Create",
                  "Read",
                  "Write",
                  "Delete",
                  "Append",
                  "AppendTo",
                  "Assign",
                  "Share",
                  "*"
                ]
              },
              "depth": {
                "type": "string",
                "enum": [
                  "User",
                  "BusinessUnit",
                  "Parent:ChildBU",
                  "Organization",
                  "None"
                ]
              }
            },
            "additionalProperties": true
          },
          "description": "role update"
        },
        "user_id": {
          "type": "string"
        },
        "team_id": {
          "type": "string"
        },
        "role_name": {
          "type": "string"
        },
        "business_unit_id": {
          "type": "string"
        },
        "backup_path": {
          "type": "string"
        },
        "compare_role": {
          "type": "string"
        },
        "only_differences": {
          "type": "boolean",
          "default": true
        },
        "display_name": {
          "type": "string"
        },
        "type": {
          "type": "string",
          "enum": [
            "string",
            "number",
            "boolean",
            "json",
            "datasource",
            "secret",
            "archival"
          ]
        },
        "default_value": {
          "description": "env_var default"
        },
        "description": {
          "type": "string"
        },
        "is_required": {
          "type": "boolean",
          "description": "env_var: require value on import"
        },
        "hint": {
          "type": "string",
          "description": "env_var (string only): placeholder hint text, max 2000 chars"
        },
        "learn_more_url": {
          "type": "string",
          "description": "env_var: documentation URL (http/https), max 2000 chars"
        },
        "input_control_config": {
          "type": [
            "object",
            "string"
          ],
          "properties": {
            "inputcontroltype": {
              "type": "string",
              "enum": [
                "dropdown",
                "toggle",
                "textbox",
                "slider"
              ]
            },
            "control": {
              "type": "object",
              "properties": {
                "minvalue": {
                  "type": "number"
                },
                "maxvalue": {
                  "type": "number"
                },
                "step": {
                  "type": "number"
                },
                "customerrormessage": {
                  "type": "string"
                }
              },
              "additionalProperties": true
            },
            "validation": {
              "type": "object",
              "properties": {
                "minlength": {
                  "type": "integer"
                },
                "maxlength": {
                  "type": "integer"
                },
                "regex": {
                  "type": "string"
                },
                "minvalue": {
                  "type": "number"
                },
                "maxvalue": {
                  "type": "number"
                },
                "maxdecimalplaces": {
                  "type": "integer"
                }
              },
              "additionalProperties": true
            }
          },
          "additionalProperties": true,
          "description": "env_var: OOB Dataverse inputcontrolconfig JSON ({inputcontroltype, control, validation})"
        },
        "optionset_names": {
          "type": "string",
          "description": "publish CSV"
        },
        "include_ribbons": {
          "type": "boolean"
        },
        "dashboards": {
          "type": "string",
          "description": "publish CSV"
        },
        "webresources": {
          "type": "string",
          "description": "publish CSV"
        },
        "include_global_optionset": {
          "type": "boolean"
        },
        "include_sitemap": {
          "type": "boolean"
        },
        "appmodules": {
          "type": "string",
          "description": "publish CSV"
        },
        "component_id": {
          "type": "string"
        },
        "component_type": {
          "type": "integer"
        },
        "add_required_components": {
          "type": "boolean",
          "default": false
        },
        "do_not_include_subcomponents": {
          "type": "boolean",
          "description": "true for component_type 1, else false"
        },
        "included_component_settings_values": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "unique_name": {
          "type": "string"
        },
        "prefix": {
          "type": "string"
        },
        "option_value_prefix": {
          "type": "integer"
        },
        "max_records": {
          "type": "integer"
        },
        "include_microsoft": {
          "type": "boolean",
          "default": false
        },
        "version": {
          "type": "string",
          "description": "x.x.x.x"
        },
        "publisher": {
          "type": "string"
        },
        "managed": {
          "type": "boolean",
          "default": false
        },
        "include_managed": {
          "type": "boolean",
          "default": false
        },
        "output_path": {
          "type": "string"
        },
        "target_version": {
          "type": "string"
        },
        "file_path": {
          "type": "string"
        },
        "overwrite_unmanaged_customizations": {
          "type": "boolean",
          "default": true
        },
        "publish_workflows": {
          "type": "boolean",
          "default": true
        },
        "holding_solution": {
          "type": "boolean",
          "default": false
        },
        "async": {
          "type": "boolean",
          "default": false
        },
        "unbound_only": {
          "type": "boolean",
          "default": false
        },
        "connection_id": {
          "type": "string"
        },
        "connector_id": {
          "type": "string"
        },
        "logical_name": {
          "type": "string"
        },
        "include_members": {
          "type": "boolean",
          "default": false
        },
        "administrator_id": {
          "type": "string"
        },
        "team_type": {
          "type": "string",
          "enum": [
            "owner",
            "access",
            "aad_security_group",
            "aad_office_group"
          ]
        },
        "aad_object_id": {
          "type": "string"
        },
        "membership_type": {
          "type": "string",
          "enum": [
            "members_and_guests",
            "members",
            "owners",
            "guests"
          ]
        },
        "name_filter": {
          "type": "string"
        },
        "secret_store": {
          "type": "string",
          "enum": [
            "azure_key_vault"
          ]
        },
        "connection_reference": {
          "type": "string"
        },
        "parameter_key": {
          "type": "string"
        },
        "variables": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "schema_name": {
                "type": "string"
              }
            },
            "additionalProperties": true
          }
        },
        "name": {
          "type": "string"
        },
        "permissions": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "entity_name": {
                "type": "string"
              },
              "attribute_name": {
                "type": "string"
              },
              "can_read": {
                "type": "boolean"
              },
              "can_create": {
                "type": "boolean"
              },
              "can_update": {
                "type": "boolean"
              },
              "can_read_unmasked": {
                "description": "0|1|3"
              }
            },
            "additionalProperties": true
          },
          "description": "field_security"
        },
        "regular_expression": {
          "type": "string"
        },
        "masked_character": {
          "type": "string"
        },
        "rule": {
          "type": "string"
        },
        "entity_name": {
          "type": "string"
        },
        "attribute_name": {
          "type": "string"
        },
        "sample_input": {
          "type": "string"
        },
        "sample_inputs": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "is_audit_enabled": {
          "type": "boolean"
        },
        "is_user_access_audit_enabled": {
          "type": "boolean"
        },
        "record_id": {
          "type": "string"
        },
        "older_than_days": {
          "type": "integer",
          "description": ">=1"
        },
        "before_date": {
          "type": "string",
          "description": "ISO UTC"
        },
        "mode": {
          "type": "string",
          "default": "bulk_delete",
          "enum": [
            "bulk_delete",
            "partitions"
          ]
        },
        "preview": {
          "type": "boolean",
          "default": true
        },
        "job_name": {
          "type": "string"
        },
        "target_type": {
          "type": "string",
          "enum": [
            "plugin_traces",
            "system_jobs",
            "bulk_delete_jobs",
            "import_files"
          ]
        },
        "status_filter": {
          "type": "string",
          "enum": [
            "completed_all",
            "succeeded",
            "canceled",
            "updated",
            "unchanged",
            "failed",
            "pending",
            "uncertain",
            "conflict",
            "restored",
            "blocked",
            "skipped"
          ]
        },
        "user_ids": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "team_ids": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "columns": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "add_columns": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "remove_columns": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "custom_only": {
          "type": "boolean",
          "default": false
        },
        "publish": {
          "type": "boolean",
          "default": true
        },
        "enabled": {
          "type": "boolean"
        },
        "scope": {
          "type": "string",
          "enum": [
            "exact",
            "role_family"
          ]
        },
        "include_disabled": {
          "type": "boolean"
        },
        "page_size": {
          "type": "integer"
        },
        "privilege_names": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "misc_privileges": {
          "type": [
            "array",
            "string"
          ],
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "operation": {
                "type": "string",
                "enum": [
                  "grant",
                  "revoke"
                ]
              },
              "depth": {
                "type": "string"
              }
            },
            "additionalProperties": true
          }
        },
        "application_id": {
          "type": "string"
        },
        "first_name": {
          "type": "string"
        },
        "last_name": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "reassign_principal_id": {
          "type": "string"
        },
        "reassign_principal_type": {
          "type": "string",
          "enum": [
            "systemuser",
            "team"
          ]
        },
        "do_not_move_all_records": {
          "type": "boolean"
        },
        "target_owner_id": {
          "type": "string"
        },
        "target_owner_type": {
          "type": "string",
          "enum": [
            "systemuser",
            "team"
          ]
        },
        "application_users_only": {
          "type": "boolean"
        },
        "parent_id": {
          "type": "string"
        },
        "division_name": {
          "type": "string"
        },
        "cost_center": {
          "type": "string"
        },
        "website_url": {
          "type": "string"
        },
        "criteria": {
          "type": "string"
        },
        "start_time": {
          "type": "string"
        },
        "timezone": {
          "type": "string"
        },
        "recurrence": {
          "type": "string"
        },
        "state": {
          "type": "string",
          "enum": [
            "active",
            "inactive",
            "suspended"
          ]
        },
        "include_operations": {
          "type": "boolean"
        },
        "iso_code": {
          "type": "string"
        },
        "symbol": {
          "type": "string"
        },
        "precision": {
          "type": "integer"
        },
        "exchange_rate": {
          "type": "number"
        },
        "include_inactive": {
          "type": "boolean"
        },
        "contract": {
          "description": "2|5|6|7|8|queue|topic|event_hub|webhook"
        },
        "url": {
          "type": "string"
        },
        "namespace_address": {
          "type": "string"
        },
        "path": {
          "type": "string"
        },
        "auth_type": {
          "description": "auth type"
        },
        "auth_value": {
          "type": "string"
        },
        "sas_key_name": {
          "type": "string"
        },
        "sas_key": {
          "type": "string"
        },
        "message_format": {
          "description": "1|2|3"
        },
        "namespace_format": {
          "description": "1|2"
        },
        "user_claim": {
          "description": "1|2|3"
        },
        "remove_steps": {
          "type": "boolean"
        },
        "absolute_url": {
          "type": "string"
        },
        "relative_url": {
          "type": "string"
        },
        "parent_type": {
          "type": "string",
          "enum": [
            "sharepointsite",
            "sharepointdocumentlocation"
          ]
        },
        "regarding_entity": {
          "type": "string"
        },
        "regarding_id": {
          "type": "string"
        },
        "is_default": {
          "type": "boolean"
        },
        "site_type": {
          "type": "integer"
        },
        "location_type": {
          "type": "integer"
        },
        "service_type": {
          "type": "integer"
        },
        "allowed_tenant_host": {
          "type": "string"
        },
        "settings_file": {
          "type": "string"
        },
        "settings_json": {
          "description": "deployment settings JSON"
        },
        "export_settings": {
          "description": "Export*Settings boolean map"
        },
        "import_job_id": {
          "type": "string"
        },
        "async_operation_id": {
          "type": "string"
        },
        "from_date": {
          "type": "string"
        },
        "to_date": {
          "type": "string"
        },
        "status": {
          "type": "string"
        },
        "cursor": {
          "type": "string"
        },
        "is_read_audit_enabled": {
          "type": "boolean"
        },
        "retention_days": {
          "type": "integer"
        },
        "postpone_until": {
          "type": "string"
        },
        "option_value": {
          "type": "integer"
        },
        "labels": {
          "description": "LCID label map"
        },
        "lcids": {
          "type": "array",
          "items": {
            "type": "integer"
          }
        },
        "queue_id": {
          "type": "string"
        },
        "queue_view_type": {
          "type": "integer"
        },
        "email_address": {
          "type": "string"
        },
        "principal_id": {
          "type": "string"
        },
        "principal_type": {
          "type": "string"
        },
        "category": {
          "type": "integer"
        },
        "object_types": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "associated_role_id": {
          "type": "string"
        },
        "associated_role_ids": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "phone": {
          "type": "string"
        },
        "address_line1": {
          "type": "string"
        },
        "address_line2": {
          "type": "string"
        },
        "city": {
          "type": "string"
        },
        "state_or_province": {
          "type": "string"
        },
        "postal_code": {
          "type": "string"
        },
        "country": {
          "type": "string"
        },
        "position_id": {
          "type": "string"
        },
        "parent_position_id": {
          "type": "string"
        },
        "model": {
          "type": "string"
        },
        "use_position_hierarchy": {
          "type": "boolean"
        },
        "max_depth": {
          "type": "integer"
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

- Manage security roles, privilege matrices, effective user privileges, role comparisons, and user/team assignments (`role`), as well as Field Security Profiles and column permissions (`field_security`).
- Manage environment variables (`env_var`), curated/raw organization and settingdefinition environment settings (`env_setting`), publishers (`publisher`), solution lifecycle (`solution`: list, detail, create, update, export, import, clone_patch, clone_solution, delete, undo, remove_active_layer), and connection references (`connection_ref`).
- Configure org/table/column auditing or purge audit history/logs (`audit`), run operational log bulk-delete cleanup (`diagnostics`), remove members from non-default teams (`team`), configure Dataverse Search indexing and Quick Find columns (`search_index`), and publish targeted or full customizations (`publish`).

## Notes

- High-impact and destructive actions (such as `solution` `import`/`delete`/`remove_active_layer`, `role`/`field_security`/`env_var`/`publisher`/`connection_ref` `delete`, disabling `audit` or `search_index`, `audit` `delete_record_history`/`purge_logs`, `diagnostics` `cleanup`, and `team` `remove_members`) enforce guardrails, System Administrator checks where applicable, and interactive MCP Elicitation (including 2FA confirmation for irreversible purges).
- Destructive actions that support recovery (`role`, `field_security`, `env_var`, `publisher`, `solution`, `connection_ref`) save an Envelope v2 backup before deleting so they can be restored via `action: "undo"` with `payload.backup_path`.
- `audit` `purge_logs` and `diagnostics` `cleanup` default `payload.preview` to `true` so you can inspect matching counts before submitting an asynchronous BulkDelete job.
- `publish` with no targets runs `PublishAllXml`; supply `target`, `entity_name`, or `payload` selectors (`entities`, `optionset_names`, `webresources`, `dashboards`, `appmodules`, `include_ribbons`, `include_sitemap`, `include_global_optionset`) for faster targeted `PublishXml`.
- Optional instruction guide via `read_instruction`: `docs://instructions_for_manage_admin` (sections: `role`, `field_security`, `env_var`, `env_settings`, `publisher`, `connection_ref`, `solution_lifecycle`, `remove_active_layer`, `audit`, `diagnostics`, `team`, `publish`).
- Replaces the former standalone tools `manage_role`, `manage_environment_variable`, and `publish_customizations` (and adds `field_security`, `env_setting`, `publisher`, `solution`, `connection_ref`, `audit`, `diagnostics`, `team`, and `search_index`).

## Example

```json
{
  "resource": "publish",
  "action": "publish",
  "target": "account,contact"
}
```

## Output

Returns a structured JSON object specific to the selected resource and action (e.g., role/profile details, effective privilege matrix, diff summary, env var/setting values, exported solution path, backup file path, bulk-delete preview/job ID, or publish confirmation) with a `[Success]`, `[DryRun]`, or `[Error]` summary.

## Prompt Examples

- "Use `manage_admin` to check the effective merged privileges of user `alice@contoso.com` on the `account` table."
- "List all unbound connection references in solution `ContosoCore` using `manage_admin` (`resource='connection_ref'`)."
- "Publish customizations only for `account` and `contact` using `manage_admin` (`resource='publish'`)."

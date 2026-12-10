## Summary

| Field | Value |
|---|---|
| Tool name | `manage_admin` |
| MCP title | `Manage roles, field security, env vars/settings, publishers, solutions, connection refs, audit, cleanup, teams, search index, and publishing` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAdminTool.cs` |
| Estimated token count | `~2970 tokens (tools/list tool JSON, o200k_base, measured 2026-12-10)` |
| Last verified | `2026-12-10 (offline MCP SDK assembly metadata)` |

## MCP Tool Description (Exact)

```text
Manage Dataverse administration, security, and deployment operations: security roles & privileges, field security, environment variables, environment settings, publishers, solutions, and PublishXml / PublishAll.

RESOURCES & ACTIONS:
- 'role': list | detail | user | effective_privileges | compare | assign | unassign | create | update | delete | copy | undo
- 'field_security': list (default) | detail (profile GUID in target) | create | update | set_permissions | assign | unassign | delete | undo
- 'env_var': list | detail | create | update | delete | clear | undo
- 'env_setting': list (default) | detail (setting key, 'orgdb_raw', or 'setting:<UniqueName>') | set (typed value) | list_definitions (overridable settingdefinition catalog)
- 'publisher': list (default) | detail | create | update | delete | undo
- 'solution': list (default) | detail | create | update | export | import (file_path .zip, Elicitation) | clone_patch | clone_solution | delete | undo | remove_active_layer (component GUID in target, Elicitation)
- 'connection_ref': list (default, optional solution_name/unbound_only) | detail | bind (payload.connection_id) | delete | undo
- 'audit': status (default) | set_org | set_table | set_column (Elicitation when disabling audit) | delete_record_history (GDPR DeleteRecordChangeHistoryRequest, SysAdmin + 2FA) | purge_logs (BulkDeleteRequest on audit older than cutoff, preview=true default, SysAdmin + 2FA)
- 'diagnostics': cleanup (BulkDeleteRequest for old plugin_traces, completed system_jobs, completed bulk_delete_jobs, or import_files; preview=true default, SysAdmin + Elicitation)
- 'team': remove_members (RemoveMembersTeamRequest for non-default owner/AAD teams, Elicitation)
- 'search_index': status (default) | set_org | set_table | set_find_columns (Dataverse Search org/table index & Quick Find View Find Columns; Elicitation when disabling org search)
- 'publish': publish (default) — targeted PublishXml or full PublishAll (when no targets are supplied)

Optional read_instruction (name | sections):
- docs://instructions_for_manage_admin | sections: role, field_security, env_var; env_setting=env_settings; publisher, connection_ref; solution=solution_lifecycle; remove_active_layer, audit, diagnostics, team, publish
Use get_context(action='whoami') to inspect the current user and direct roles, and inspect_diagnostics(resource='system_jobs') to monitor async publish jobs.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'role', 'field_security', 'env_var', 'env_setting', 'publisher', 'solution', 'connection_ref', 'audit', 'diagnostics', 'team', 'search_index', or 'publish'. |
| `action` | `string` | No | - | Action: field_security='list' (default)\|'detail'\|'create'\|'update'\|'set_permissions'\|'assign'\|'unassign'\|'delete'\|'undo'; role='list'\|'detail'\|'user'\|'effective_privileges'\|'compare'\|'assign'\|'unassign'\|'create'\|'update'\|'delete'\|'copy'\|'undo'; env_var='list'\|'detail'\|'create'\|'update'\|'delete'\|'clear'\|'undo'; env_setting='list' (default)\|'detail'\|'set'\|'list_definitions'; publisher='list' (default)\|'detail'\|'create'\|'update'\|'delete'\|'undo'; solution='list' (default)\|'detail'\|'create'\|'update'\|'export'\|'import'\|'clone_patch'\|'clone_solution'\|'delete'\|'undo'\|'remove_active_layer'; connection_ref='list' (default)\|'detail'\|'bind'\|'delete'\|'undo'; audit='status' (default)\|'set_org'\|'set_table'\|'set_column'\|'delete_record_history'\|'purge_logs'; diagnostics='cleanup' (default); team='remove_members' (default); search_index='status' (default)\|'set_org'\|'set_table'\|'set_find_columns'; publish='publish' (default). |
| `target` | `string, null` | No | `null` | Primary target: field_security profile GUID, role GUID/name, variable_name for env_var, env_setting key ('orgdb_raw', curated key, or 'setting:<UniqueName>'), publisher GUID/name/prefix, solution GUID/name (or component object GUID for solution remove_active_layer), or comma-separated entities for publish. |
| `entity_name` | `string, null` | No | `null` | role: filter privileges by entity (detail/user); publish: fallback entity list when target is empty. |
| `solution_name` | `string, null` | No | `null` | Unmanaged solution Display or unique name (role create/update/copy, env_var list/create). |
| `payload` | `object` | No | - | Resource-specific JSON object. publisher: {unique_name, display_name, description, prefix, option_value_prefix, max_records, include_microsoft}. solution lifecycle: {unique_name, display_name, description, version, publisher, managed, include_managed, max_records, output_path, target_version}. solution remove_active_layer: {component_type}. |
| `env` | `string, null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'role', 'field_security', 'env_var', 'env_setting', 'publisher', 'solution', 'connection_ref', 'audit', 'diagnostics', 'team', 'search_index', or 'publish'.",
      "type": "string",
      "enum": [
        "role",
        "field_security",
        "env_var",
        "env_setting",
        "publisher",
        "solution",
        "connection_ref",
        "audit",
        "diagnostics",
        "team",
        "search_index",
        "publish"
      ]
    },
    "action": {
      "description": "Action: field_security='list' (default)|'detail'|'create'|'update'|'set_permissions'|'assign'|'unassign'|'delete'|'undo'; role='list'|'detail'|'user'|'effective_privileges'|'compare'|'assign'|'unassign'|'create'|'update'|'delete'|'copy'|'undo'; env_var='list'|'detail'|'create'|'update'|'delete'|'clear'|'undo'; env_setting='list' (default)|'detail'|'set'|'list_definitions'; publisher='list' (default)|'detail'|'create'|'update'|'delete'|'undo'; solution='list' (default)|'detail'|'create'|'update'|'export'|'import'|'clone_patch'|'clone_solution'|'delete'|'undo'|'remove_active_layer'; connection_ref='list' (default)|'detail'|'bind'|'delete'|'undo'; audit='status' (default)|'set_org'|'set_table'|'set_column'|'delete_record_history'|'purge_logs'; diagnostics='cleanup' (default); team='remove_members' (default); search_index='status' (default)|'set_org'|'set_table'|'set_find_columns'; publish='publish' (default).",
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
        "delete",
        "copy",
        "undo",
        "clear",
        "set",
        "list_definitions",
        "export",
        "import",
        "clone_patch",
        "clone_solution",
        "remove_active_layer",
        "bind",
        "status",
        "set_org",
        "set_table",
        "set_column",
        "delete_record_history",
        "purge_logs",
        "cleanup",
        "remove_members",
        "set_find_columns",
        "publish"
      ]
    },
    "target": {
      "description": "Primary target: field_security profile GUID, role GUID/name, variable_name for env_var, env_setting key ('orgdb_raw', curated key, or 'setting:<UniqueName>'), publisher GUID/name/prefix, solution GUID/name (or component object GUID for solution remove_active_layer), or comma-separated entities for publish.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "entity_name": {
      "description": "role: filter privileges by entity (detail/user); publish: fallback entity list when target is empty.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Unmanaged solution Display or unique name (role create/update/copy, env_var list/create).",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "payload": {
      "description": "Resource-specific JSON object. publisher: {unique_name, display_name, description, prefix, option_value_prefix, max_records, include_microsoft}. solution lifecycle: {unique_name, display_name, description, version, publisher, managed, include_managed, max_records, output_path, target_version}. solution remove_active_layer: {component_type}.",
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "value": {
          "description": "env_var or env_setting. Value matching the variable or setting type."
        },
        "filter": {
          "type": "string",
          "description": "env_setting list_definitions. Optional case-insensitive filter on setting definition unique name or display name."
        },
        "privileges": {
          "type": [
            "array",
            "string"
          ],
          "description": "role update. Security privilege changes.",
          "items": {
            "type": "object",
            "description": "Security privilege.",
            "properties": {
              "entity": {
                "type": "string",
                "description": "Table logical name."
              },
              "right": {
                "type": "string",
                "description": "Access right such as Read."
              },
              "depth": {
                "type": "string",
                "description": "Privilege depth such as User."
              }
            },
            "additionalProperties": true
          }
        },
        "user_id": {
          "type": "string",
          "description": "role or field_security. User GUID."
        },
        "team_id": {
          "type": "string",
          "description": "role or field_security. Team GUID."
        },
        "role_id": {
          "type": "string",
          "description": "role. Legacy security role GUID selector. Use top-level target."
        },
        "role_name": {
          "type": "string",
          "description": "role. Name for a new or renamed role, or a name filter. Use top-level target to select an existing role when supported."
        },
        "business_unit_id": {
          "type": "string",
          "description": "role. Business unit GUID."
        },
        "backup_path": {
          "type": "string",
          "description": "undo. Path to the Envelope v2 backup file."
        },
        "compare_role": {
          "type": "string",
          "description": "role compare. Second role GUID or name."
        },
        "only_differences": {
          "type": "boolean",
          "description": "role compare. Return only differences.",
          "default": true
        },
        "variable_name": {
          "type": "string",
          "description": "env_var. Legacy environment variable schema name. Use top-level target."
        },
        "display_name": {
          "type": "string",
          "description": "Display label for the variable, publisher, or solution."
        },
        "type": {
          "type": "string",
          "description": "env_var. Environment variable type."
        },
        "default_value": {
          "description": "env_var. Default value matching the variable type."
        },
        "description": {
          "type": "string",
          "description": "Description of the selected component."
        },
        "entities": {
          "type": "string",
          "description": "publish. Legacy comma-separated table selector. Use top-level target."
        },
        "optionset_names": {
          "type": "string",
          "description": "publish. Comma-separated Global choice unique names."
        },
        "include_ribbons": {
          "type": "boolean",
          "description": "publish. Include ribbons."
        },
        "dashboards": {
          "type": "string",
          "description": "publish. Comma-separated Dashboard GUIDs."
        },
        "webresources": {
          "type": "string",
          "description": "publish. Comma-separated Web resource GUIDs."
        },
        "include_global_optionset": {
          "type": "boolean",
          "description": "publish. Include global choices."
        },
        "include_sitemap": {
          "type": "boolean",
          "description": "publish. Include the sitemap."
        },
        "appmodules": {
          "type": "string",
          "description": "publish. Comma-separated Model-driven app GUIDs."
        },
        "component_type": {
          "type": "integer",
          "description": "solution remove_active_layer. Solution component type code."
        },
        "unique_name": {
          "type": "string",
          "description": "publisher or solution. Unique name when creating. Use top-level target to select an existing publisher or solution."
        },
        "prefix": {
          "type": "string",
          "description": "publisher create or update. Customization prefix."
        },
        "option_value_prefix": {
          "type": "integer",
          "description": "publisher create or update. Numeric choice value prefix."
        },
        "max_records": {
          "type": "integer",
          "description": "List result limit. Default depends on resource."
        },
        "include_microsoft": {
          "type": "boolean",
          "description": "publisher list. Include Microsoft publishers.",
          "default": false
        },
        "version": {
          "type": "string",
          "description": "solution create or update. Four-part version."
        },
        "publisher": {
          "type": "string",
          "description": "solution create. Publisher GUID, unique name, or prefix."
        },
        "managed": {
          "type": "boolean",
          "description": "solution export. Export as managed.",
          "default": false
        },
        "include_managed": {
          "type": "boolean",
          "description": "solution list. Include managed solutions.",
          "default": false
        },
        "output_path": {
          "type": "string",
          "description": "solution export. Local output path."
        },
        "target_version": {
          "type": "string",
          "description": "solution clone. New four-part version."
        },
        "file_path": {
          "type": "string",
          "description": "solution import. Local solution ZIP path."
        },
        "overwrite_unmanaged_customizations": {
          "type": "boolean",
          "description": "solution import. Overwrite unmanaged customizations.",
          "default": true
        },
        "publish_workflows": {
          "type": "boolean",
          "description": "solution import. Activate imported workflows where applicable.",
          "default": true
        },
        "holding_solution": {
          "type": "boolean",
          "description": "solution import. Stage a holding solution.",
          "default": false
        },
        "async": {
          "type": "boolean",
          "description": "solution import. Run asynchronously.",
          "default": false
        },
        "unbound_only": {
          "type": "boolean",
          "description": "connection_ref list. Include only unbound references.",
          "default": false
        },
        "connection_id": {
          "type": "string",
          "description": "connection_ref bind. Connection identifier."
        },
        "name": {
          "type": "string",
          "description": "field_security create or update. Profile name."
        },
        "permissions": {
          "type": "array",
          "description": "field_security set_permissions. Per-column permissions.",
          "items": {
            "type": "object",
            "description": "Field security permissions.",
            "properties": {
              "entity_name": {
                "type": "string",
                "description": "Table logical name."
              },
              "attribute_name": {
                "type": "string",
                "description": "Column logical name."
              },
              "can_read": {
                "type": "boolean",
                "description": "Allow read."
              },
              "can_create": {
                "type": "boolean",
                "description": "Allow setting on create."
              },
              "can_update": {
                "type": "boolean",
                "description": "Allow update."
              }
            },
            "additionalProperties": true
          }
        },
        "is_audit_enabled": {
          "type": "boolean",
          "description": "audit. Enable auditing for the selected scope."
        },
        "is_user_access_audit_enabled": {
          "type": "boolean",
          "description": "audit set_org. Enable user access auditing."
        },
        "record_id": {
          "type": "string",
          "description": "audit delete_record_history. Record GUID whose audit history will be purged."
        },
        "older_than_days": {
          "type": "integer",
          "description": "audit purge_logs or diagnostics cleanup. Delete rows older than N days (>= 1)."
        },
        "before_date": {
          "type": "string",
          "description": "audit purge_logs. ISO 8601 UTC cutoff date in the past."
        },
        "mode": {
          "type": "string",
          "description": "audit purge_logs. 'bulk_delete' (default, BulkDeleteRequest on audit) or 'partitions' (DeleteAuditDataRequest by EndDate for partition-based/CMK audit purge).",
          "default": "bulk_delete"
        },
        "preview": {
          "type": "boolean",
          "description": "audit purge_logs or diagnostics cleanup. Preview without submitting a BulkDelete job.",
          "default": true
        },
        "job_name": {
          "type": "string",
          "description": "audit purge_logs or diagnostics cleanup. Optional asynchronous BulkDelete job name."
        },
        "target_type": {
          "type": "string",
          "description": "diagnostics cleanup. Target log table: plugin_traces, system_jobs, bulk_delete_jobs, or import_files."
        },
        "status_filter": {
          "type": "string",
          "description": "diagnostics cleanup (system_jobs/bulk_delete_jobs). completed_all (default), succeeded, failed, or canceled."
        },
        "user_ids": {
          "type": "array",
          "description": "team remove_members. Array of SystemUser GUIDs to remove from the team.",
          "items": {
            "type": "string"
          }
        },
        "columns": {
          "type": "array",
          "description": "audit set_column or search_index set_find_columns. Column logical names.",
          "items": {
            "type": "string"
          }
        },
        "add_columns": {
          "type": "array",
          "description": "search_index set_find_columns. Columns to add.",
          "items": {
            "type": "string"
          }
        },
        "remove_columns": {
          "type": "array",
          "description": "search_index set_find_columns. Columns to remove.",
          "items": {
            "type": "string"
          }
        },
        "custom_only": {
          "type": "boolean",
          "description": "audit or search_index status. Show only custom tables.",
          "default": false
        },
        "publish": {
          "type": "boolean",
          "description": "audit or search_index. Publish after a supported change.",
          "default": true
        },
        "enabled": {
          "type": "boolean",
          "description": "search_index. Enable or disable search."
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

```text
This tool does not require any MCP resources.
```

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

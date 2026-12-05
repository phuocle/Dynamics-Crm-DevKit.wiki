## Summary

| Field | Value |
|---|---|
| Tool name | `manage_admin` |
| MCP title | Manage Dataverse security roles, environment variables, organization settings, publishers, solutions, and publishing |
| Category | mutation |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageAdminTool.cs` |
| Estimated token count | ~2795 tokens (char_count/4, 2026-12-05) |
| Last verified | 2026-12-05 (CLI protocol metadata via offline in-process MCP probe of the current build) |

## MCP Tool Description (Exact)

```text
Manage Dataverse administration, security, and deployment operations: security roles & privileges, field security, environment variables, organization settings, publishers, solutions, and PublishXml / PublishAll.

RESOURCES & ACTIONS:
- 'role': list | detail | user | effective_privileges | compare | assign | unassign | create | update | delete | copy | restore
- 'field_security': list (default) | detail (profile GUID in target) | create | update | set_permissions | assign | unassign
- 'env_var': list | detail | create | update | delete | clear
- 'org_setting': list (default) | detail (setting key as target) | set (typed value)
- 'publisher': list (default) | detail | create | update
- 'solution': list (default) | detail | create | update | export | import (file_path .zip, Elicitation) | clone_patch | clone_solution | delete (unmanaged, Elicitation) | remove_active_layer (component GUID in target, Elicitation)
- 'connection_ref': list (default, optional solution_name/unbound_only) | detail | bind (payload.connection_id)
- 'audit': status (default) | set_org | set_table | set_column (Elicitation when disabling audit)
- 'search_index': status (default) | set_org | set_table | set_find_columns (Dataverse Search org/table index & Quick Find View Find Columns; Elicitation when disabling org search)
- 'publish': publish (default) — targeted PublishXml or full PublishAll (when no targets are supplied)

Optional read_instruction (name | sections):
- docs://instructions_for_manage_admin | sections: role, field_security, env_var; org_setting=org_settings; publisher; solution=solution_lifecycle; remove_active_layer, audit, publish
Use get_context(action='whoami') to inspect the current user and direct roles, and inspect_diagnostics(resource='system_jobs') to monitor async publish jobs.
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `resource` | `string` | Yes | - | Required: 'role', 'field_security', 'env_var', 'org_setting', 'publisher', 'solution', 'connection_ref', 'audit', 'search_index', or 'publish'. |
| `action` | `string` | No | - | Action: field_security='list' (default)\|'detail'\|'create'\|'update'\|'set_permissions'\|'assign'\|'unassign'; role='list'\|'detail'\|'user'\|'effective_privileges'\|'compare'\|'assign'\|'unassign'\|'create'\|'update'\|'delete'\|'copy'\|'restore'; env_var='list'\|'detail'\|'create'\|'update'\|'delete'\|'clear'; org_setting='list' (default)\|'detail'\|'set'; publisher='list' (default)\|'detail'\|'create'\|'update'; solution='list' (default)\|'detail'\|'create'\|'update'\|'export'\|'import'\|'clone_patch'\|'clone_solution'\|'delete'\|'remove_active_layer'; connection_ref='list' (default)\|'detail'\|'bind'; audit='status' (default)\|'set_org'\|'set_table'\|'set_column'; search_index='status' (default)\|'set_org'\|'set_table'\|'set_find_columns'; publish='publish' (default). |
| `target` | `string \| null` | No | `null` | Primary target: field_security profile GUID, role GUID/name, variable_name for env_var, org_setting key, publisher GUID/name/prefix, solution GUID/name (or component object GUID for solution remove_active_layer), or comma-separated entities for publish. |
| `entity_name` | `string \| null` | No | `null` | role: filter privileges by entity (detail/user); publish: fallback entity list when target is empty. |
| `solution_name` | `string \| null` | No | `null` | Unmanaged solution Display or unique name (role create/update/copy, env_var list/create). |
| `payload` | `object` | No | - | Resource-specific JSON object. publisher: {unique_name, display_name, description, prefix, option_value_prefix, max_records, include_microsoft}. solution lifecycle: {unique_name, display_name, description, version, publisher, managed, include_managed, max_records, output_path, target_version}. solution remove_active_layer: {component_type}. |
| `env` | `string \| null` | No | `null` | Optional .env connection group: numeric id ("1"), alias ("prod"), or "default". Omit for startup connection. Call get_context(action='connections') to list groups. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "resource": {
      "description": "Required: 'role', 'field_security', 'env_var', 'org_setting', 'publisher', 'solution', 'connection_ref', 'audit', 'search_index', or 'publish'.",
      "type": "string",
      "enum": [
        "role",
        "field_security",
        "env_var",
        "org_setting",
        "publisher",
        "solution",
        "connection_ref",
        "audit",
        "search_index",
        "publish"
      ]
    },
    "action": {
      "description": "Action: field_security='list' (default)|'detail'|'create'|'update'|'set_permissions'|'assign'|'unassign'; role='list'|'detail'|'user'|'effective_privileges'|'compare'|'assign'|'unassign'|'create'|'update'|'delete'|'copy'|'restore'; env_var='list'|'detail'|'create'|'update'|'delete'|'clear'; org_setting='list' (default)|'detail'|'set'; publisher='list' (default)|'detail'|'create'|'update'; solution='list' (default)|'detail'|'create'|'update'|'export'|'import'|'clone_patch'|'clone_solution'|'delete'|'remove_active_layer'; connection_ref='list' (default)|'detail'|'bind'; audit='status' (default)|'set_org'|'set_table'|'set_column'; search_index='status' (default)|'set_org'|'set_table'|'set_find_columns'; publish='publish' (default).",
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
        "restore",
        "clear",
        "set",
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
        "set_find_columns",
        "publish"
      ]
    },
    "target": {
      "description": "Primary target: field_security profile GUID, role GUID/name, variable_name for env_var, org_setting key, publisher GUID/name/prefix, solution GUID/name (or component object GUID for solution remove_active_layer), or comma-separated entities for publish.",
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
          "description": "env_var or org_setting. Value matching the variable or setting type."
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
          "description": "role restore. Local role backup path."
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

This tool does not require any MCP resources.

## When To Use

Administer security, settings, solutions, connection references, search, audits, and publishing.

## Notes

- Use target for the selected role, variable, solution or setting. Check the guide for each action’s selector and payload.
- Role deletion, environment variable delete/clear, solution import/clone/delete/layer removal, and supported audit/search disable actions follow the Elicitation policy.
- For solution import, pass the ZIP path in payload.file_path. Set payload.async for asynchronous import and use the returned asyncOperationId to check system jobs. For connection reference detail or bind, pass its GUID or logical name in target. Bind takes payload.connection_id.
- Publishing with no targets runs PublishAll. Provide target or supported payload selectors to scope a publish.
- See [dry-run and confirmation](cli-mcp#dry-run-and-confirmation) for startup policy and approval behavior.
- Instruction guide sections are indexed at the end of the tool description and read with `read_instruction`; both `name` and `section` are required, and the `docs://` guides are not MCP resources.

## Example

```json
{
  "resource": "solution",
  "action": "list"
}
```

```json
{
  "resource": "publish",
  "action": "publish",
  "target": "account"
}
```

## Output

Returns resource-specific listings or operation results. Asynchronous imports return job identifiers. Publish results indicate the target scope and publish outcome.

## Prompt Examples

- "List the unmanaged solutions in dev."
- "Check audit configuration for Account."
- "Publish only the Account table customizations."

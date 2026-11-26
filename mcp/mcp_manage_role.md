## Summary

| Field | Value |
|---|---|
| Tool name | `manage_role` |
| MCP title | `Manage security roles` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRoleTool.cs` |
| Estimated token count | `~1306 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last live verification | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse security roles: list/detail/user, assign/unassign, create/update/delete/copy and restore. Mutations require System Administrator. list shows root roles; user includes direct and team-inherited roles.

update/delete save a pre-change backup; restore takes backupPath. Restoring a deleted role creates a new role ID and does not restore user/team assignments. Managed roles cannot be deleted; copy them instead. Ambiguous role-name matches return candidates.

Use user with entity_name to inspect effective privileges; detail shows role privileges. Use whoami for the current user.

WHEN TO USE:
- Debug 'access denied' (action='user' + entity_name)
- Audit role privileges (action='detail')
- Provision access (assign/unassign or create/copy)
- Roll back a bad privilege update or a mistaken delete (action='restore')

RELATED TOOLS:
- whoami → verify the connected user and their direct roles
- manage_record → read/create/update role and team records directly
- execute_fetchxml → query roles and privileges with deterministic filters
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | Yes | `""` | list, detail, user, assign, unassign, create, update, delete, copy, restore. |
| `user_id` | `string` | No | `""` | Email or GUID. Required for user; assign/unassign require user_id or team_id. |
| `team_id` | `string` | No | `""` | Team GUID or exact name. assign/unassign: assign the role to this team instead of a user (members inherit it). |
| `role_id` | `string` | No | `""` | Role GUID. For detail only, this may also be a role name; if empty, role_name is used. Required: detail/assign/unassign/update/delete/copy. |
| `role_name` | `string` | No | `""` | list: filter (contains). detail: role display name when role_id is empty. create/update/copy: new name. |
| `business_unit_id` | `string` | No | `""` | BU GUID. list: filter. create: target BU (empty = root). |
| `entity_name` | `string` | No | `""` | detail/user: filter privileges by entity Display Name or logical name. |
| `privileges` | `string` | No | `""` | update only. JSON array: [{"entity":"account","right":"Read","depth":"Organization"},...]. entity = Display Name or logical name. activitypointer, activity, and email use shared activity privileges; right = Create\|Read\|Write\|Delete\|Append\|AppendTo\|Assign\|Share, or '*' for available rights on the entity; depth = User\|BusinessUnit\|Parent:ChildBU\|Organization (broadest coverage: User < BusinessUnit < Parent:ChildBU < Organization), or None to remove. |
| `backup_path` | `string` | No | `""` | restore only: .role.json backup file path written by update/delete (result's backupPath). Backups are at .devkit/manage_role/. |
| `max_records` | `integer` | No | `50` | list only. Max 250. |
| `env` | `string` | No | `null` | Optional .env connection group: numeric id such as "1", alias such as "prod", or "default" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups. |
| `solution_name` | `string` | No | `null` | Optional unmanaged solution display or unique name for create, update, or copy. Update can add an existing role with just role_id and solution_name. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "list, detail, user, assign, unassign, create, update, delete, copy, restore.",
      "type": "string",
      "default": ""
    },
    "user_id": {
      "description": "Email or GUID. Required for user; assign/unassign require user_id or team_id.",
      "type": "string",
      "default": ""
    },
    "team_id": {
      "description": "Team GUID or exact name. assign/unassign: assign the role to this team instead of a user (members inherit it).",
      "type": "string",
      "default": ""
    },
    "role_id": {
      "description": "Role GUID. For detail only, this may also be a role name; if empty, role_name is used. Required: detail/assign/unassign/update/delete/copy.",
      "type": "string",
      "default": ""
    },
    "role_name": {
      "description": "list: filter (contains). detail: role display name when role_id is empty. create/update/copy: new name.",
      "type": "string",
      "default": ""
    },
    "business_unit_id": {
      "description": "BU GUID. list: filter. create: target BU (empty = root).",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "detail/user: filter privileges by entity Display Name or logical name.",
      "type": "string",
      "default": ""
    },
    "privileges": {
      "description": "update only. JSON array: [{\"entity\":\"account\",\"right\":\"Read\",\"depth\":\"Organization\"},...]. entity = Display Name or logical name. activitypointer, activity, and email use shared activity privileges; right = Create|Read|Write|Delete|Append|AppendTo|Assign|Share, or '*' for available rights on the entity; depth = User|BusinessUnit|Parent:ChildBU|Organization (broadest coverage: User < BusinessUnit < Parent:ChildBU < Organization), or None to remove.",
      "type": "string",
      "default": ""
    },
    "backup_path": {
      "description": "restore only: .role.json backup file path written by update/delete (result's backupPath). Backups are at .devkit/manage_role/.",
      "type": "string",
      "default": ""
    },
    "max_records": {
      "description": "list only. Max 250.",
      "type": "integer",
      "default": 50
    },
    "env": {
      "description": "Optional .env connection group: numeric id such as \"1\", alias such as \"prod\", or \"default\" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "solution_name": {
      "description": "Optional unmanaged solution display or unique name for create, update, or copy. Update can add an existing role with just role_id and solution_name.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Debug an "access denied" report: run `user` with the user's email and `entity_name` to see their effective privileges on that table, including roles inherited through teams (`rolesViaTeams`).
- Audit what a role can actually do — `detail` groups privileges by entity with right and depth, optionally narrowed to one entity.
- Provision access by assigning a role to a user or a team (members inherit it), or removing it again.
- Create an empty role in a business unit, or `copy` an existing role as a starting point for a variation.
- Change a role's privileges in one call (`update` with a privileges JSON array), rename it, or delete a role that is no longer needed — then roll back mistakes via `restore` from the saved backup.

## Notes

- Every mutating action (`assign`, `unassign`, `create`, `update`, `delete`, `copy`, `restore`) requires the System Administrator role; the gate error tells you what to do otherwise.
- `update` and `delete` save a pre-change `.role.json` backup under `.devkit/manage_role/` and return its `backupPath`; `restore` takes that path (restoring a deleted role re-creates it with a new role ID and does not restore user/team assignments).
- A role must be customizable to rename it or change its privileges. Managed roles cannot be deleted. Use `copy` to create a customizable role from an existing one. Ambiguous role-name matches return candidate roles.
- Privilege depths are ordered `User < BusinessUnit < Parent:ChildBU < Organization`. Use `right: "*"` to grant the rights available for the table. For organization-owned tables, `*` skips `Assign` and `Share`. Use `depth: "None"` to remove a right, or combine it with `*` to remove the table's current rights.
- `activitypointer`, `activity`, and `email` resolve to the shared Activity privileges, such as `prvCreateActivity` and `prvReadActivity`.
- Dry-run mode: assign/unassign/create/update/delete/copy/restore all return a `[DryRun]` summary (`status: "not_executed"`) without changing security.
- `list` shows root roles only (copies under `parentroleid` are hidden) and clamps `max_records` to 1-250; `detail` may accept a role name when `role_id` is omitted.
- Use `whoami` first to confirm which user the MCP connection is running as.

## Add a security role to a solution

Pass an unmanaged solution's display name or unique name as `solution_name` on `create`, `update`, or `copy`. To add an existing role without renaming it or changing its privileges, pass only `role_id` and `solution_name` with `action: "update"`.

```json
{
  "action": "update",
  "role_id": "00000000-0000-0000-0000-000000000001",
  "solution_name": "contoso_customizations"
}
```

The tool uses `AddSolutionComponentRequest` for the role with automatic dependency inclusion disabled. Dry-run previews the addition and performs no writes.

## Example

```json
{
  "action": "update",
  "role_id": "9b9911da-0f82-4876-a162-c28dfe50361e",
  "privileges": "[{\"entity\":\"account\",\"right\":\"Read\",\"depth\":\"BusinessUnit\"},{\"entity\":\"contact\",\"right\":\"*\",\"depth\":\"User\"}]"
}
```

## Output

`list` and `detail` return role information in `roles`, and `detail` includes `privilegeGroups` with rights and depths by entity. `user` returns the user, direct roles, and `rolesViaTeams`. Operations that save a backup return its `backupPath`. Dry-run returns a `[DryRun]` summary with `status: "not_executed"`.

When you provide `solution_name`, check `isAddToSolution` for the outcome. A successful addition returns `isAddToSolution: true` and `addToSolutionMethod: "AddSolutionComponentRequest"`. A failed addition returns `isAddToSolution: false` and explains the failure in the summary. An update that only adds an existing role to a solution returns no `backupPath`.

## Prompt Examples

- "Show me how to use `manage_role` to grant the Salesperson role Read access to the custom Project table at business-unit depth."
- "Use `manage_role` to find out which roles the user jane@contoso.com has, directly and through teams."
- "Check the effective account privileges of that user with `manage_role` and summarize what I should do next."

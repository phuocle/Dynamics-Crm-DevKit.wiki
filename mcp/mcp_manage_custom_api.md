# manage_custom_api

Inspect and manage Dataverse Custom APIs and their request parameters and response properties. The MCP catalog marks this tool as a mutation tool. The `list` and `detail` actions are read-only.

| Action | Inputs and behavior |
| --- | --- |
| `list` | Optional `entity_name`, `status` (`active`, `inactive`, or `all`), `include_microsoft` (includes managed APIs, default `false`), and `max_records` (default 100, maximum 500). |
| `detail` | Set `api_name` to the display name, unique name, or GUID. Returns API metadata, request parameters, response properties, and plugin binding. |
| `create` | Requires `solution_name` and `display_name`. Use an unmanaged solution's unique or display name. `api_name` must use the publisher prefix when supplied. The tool derives it from `display_name` when omitted and rejects the reserved prefix `new`. |
| `update` | Requires `api_name`. Set `display_name`, `description`, `is_private`, or `execute_privilege_name`, or change request parameters and response properties. Optional `solution_name` applies to newly added parameters and properties. |
| `delete` | Requires `api_name`. Permanently deletes an unmanaged Custom API. |

Use the optional `env` argument to select a configured Dataverse connection. See `connection_list` for available connections.

On create, `binding_type` defaults to `Global`. Supply `entity_name` for `Entity` or `EntityCollection`. Other create options include `is_function`, `is_private`, `allowed_custom_processing_step_type`, `workflow_sdk_step_enabled`, and `execute_privilege_name`. Binding, function mode, allowed processing step type, and workflow SDK step enablement are set at creation. `update` and `delete` are blocked for managed APIs and APIs backing Power Fx functions.

Pass `request_parameters` and `response_properties` as JSON array strings. On update, set each item's `action` to `add`, `update`, or `remove`. With the action omitted, existing names are updated and new names are added. New items require a `name` and `type`, and can set `logical_entity_name` where applicable. Request parameters can also set `is_optional` on creation. For existing items, update `display_name` or `description`.

When an action writes several records, Dataverse runs the writes in a single transaction and rolls back all of them if one fails. Dry-run shows the proposed change with `status: "not_executed"`.

## Examples

List APIs bound to `account`.

```json
{"action":"list","entity_name":"account"}
```

Inspect one API.

```json
{"action":"detail","api_name":"ntf_SendNotification"}
```

Create an API and one request parameter in an unmanaged solution with publisher prefix `ntf`.

```json
{
  "action": "create",
  "display_name": "Send Notification",
  "solution_name": "notification",
  "request_parameters": "[{\"name\":\"ntf_To\",\"type\":\"String\",\"is_optional\":true}]"
}
```

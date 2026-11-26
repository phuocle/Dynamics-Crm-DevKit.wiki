## Summary

| Field | Value |
|---|---|
| Tool name | `manage_record` |
| MCP title | `Manage a single record (CRUD)` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRecordTool.cs` |
| Estimated token count | `~614 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last live verification | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage a single Dataverse record. Read-only actions are read and list_solutions. Mutations are create, update, delete (irreversible), associate, disassociate, add_to_solution, remove_from_solution, and add_solution_component. Record changes are live immediately.

For create, use solution_name to include a supported solution component, such as a connection reference, workflow (cloud flow), or security role, in an unmanaged solution.

Use add_to_solution or remove_from_solution with entity_name, record_id, and solution_name to change unmanaged solution membership for an existing connectionreference, workflow, or role. Both preserve the record.

Use list_solutions with entity_name and record_id to list managed and unmanaged solutions containing a connectionreference, workflow, or role.

Use add_solution_component with record_id (the component GUID or metadata ID), component_type (a name or integer ID), and solution_name to attach an existing unmanaged component to a custom unmanaged solution. Automatic inclusion of required components and subcomponents is disabled.

WHEN TO USE:
- Create / read / update / delete a single record by GUID
- Partial-update specific fields without rewriting whole record
- Associate/disassociate two records via an N:N relationship
- Verify a record before destructive changes

For field value formats, lookup targets and delete considerations, read docs://data_operations_guide before constructing fields_json.

RELATED TOOLS:
- get_tables → entity/attribute names before building fields_json
- execute_fetchxml → find lookup GUIDs and record_id
- upsert_records → bulk create or update multiple records
- execute_webapi → raw OData JSON/annotations
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | Yes | `""` | 'create', 'read', 'update', 'delete', 'associate', 'disassociate', 'add_to_solution', 'remove_from_solution', 'list_solutions', 'add_solution_component'. |
| `entity_name` | `string` | Except add_solution_component | `""` | Entity logical name (e.g., 'account'). Omit for add_solution_component. |
| `record_id` | `string` | Except create | `""` | GUID of the primary record. Required for all actions except create, where it must be empty. |
| `fields_json` | `string` | Create/update | `""` | JSON object of field values. Required: create/update. Polymorphic lookup: 'fieldname@targetentity' key. Activity party fields (to/from/cc/bcc/requiredattendees/optionalattendees): JSON array of {"id":"<guid>","type":"<entity>"}. Single party auto-wrapped: {"id":"<guid>","type":"<entity>"}. Optional: "addressused":"email". Regular lookup: {"fieldname": "guid"}. |
| `columns` | `string` | No | `""` | Read only. Comma-separated columns. Empty = all. |
| `related_entity_name` | `string` | Associate/disassociate | `""` | Related Entity Name for associate/disassociate. |
| `related_record_id` | `string` | Associate/disassociate | `""` | Related Record GUID for associate/disassociate. |
| `relationship_name` | `string` | Associate/disassociate | `""` | N:N Relationship Name for associate/disassociate. |
| `env` | `string` | No | `null` | Optional .env connection group: numeric id such as "1", alias such as "prod", or "default" for the unnumbered group. Omit to use the startup connection. Use connection_list to list groups. |
| `solution_name` | `string` | Add/remove membership | `null` | Unmanaged solution display or unique name. Required for add_to_solution, remove_from_solution, and add_solution_component. Optional when creating a supported component record. |
| `component_type` | `string` or `integer` | Add component | `null` | Required for add_solution_component only. Component type name (e.g., 'workflow', 'connectionreference', or 'role') or integer ID as returned by get_solution_components. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'create', 'read', 'update', 'delete', 'associate', 'disassociate', 'add_to_solution', 'remove_from_solution', 'list_solutions', 'add_solution_component'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity logical name (e.g., 'account'). Omit for add_solution_component.",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "GUID of the primary record. Required for all actions except create, where it must be empty.",
      "type": "string",
      "default": ""
    },
    "fields_json": {
      "description": "JSON object of field values. Required: create/update. Polymorphic lookup: 'fieldname@targetentity' key. Activity party fields (to/from/cc/bcc/requiredattendees/optionalattendees): JSON array of {\"id\":\"<guid>\",\"type\":\"<entity>\"}. Single party auto-wrapped: {\"id\":\"<guid>\",\"type\":\"<entity>\"}. Optional: \"addressused\":\"email\". Regular lookup: {\"fieldname\": \"guid\"}.",
      "type": "string",
      "default": ""
    },
    "columns": {
      "description": "Read only. Comma-separated columns. Empty = all.",
      "type": "string",
      "default": ""
    },
    "related_entity_name": {
      "description": "Related Entity Name for associate/disassociate.",
      "type": "string",
      "default": ""
    },
    "related_record_id": {
      "description": "Related Record GUID for associate/disassociate.",
      "type": "string",
      "default": ""
    },
    "relationship_name": {
      "description": "N:N Relationship Name for associate/disassociate.",
      "type": "string",
      "default": ""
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
      "description": "Unmanaged solution display or unique name. Required for add_to_solution, remove_from_solution, and add_solution_component. Optional when creating a supported component record.",
      "type": [
        "string",
        "null"
      ],
      "default": null
    },
    "component_type": {
      "description": "Required for add_solution_component only. Component type name (e.g., 'workflow', 'connectionreference', or 'role') or integer ID as returned by get_solution_components.",
      "type": [
        "string",
        "integer",
        "null"
      ],
      "default": null
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | The tool description says to read docs://data_operations_guide before constructing fields_json — it defines the field value formats, lookup targets, and delete considerations used by create/update. |

## When To Use

- Create or update a single record with any mix of field types (text, money, option values, lookups, activity party lists) in one call — updates are partial, only the fields you pass change.
- Read a record by GUID before deleting or modifying it, optionally narrowing the payload with a `columns` list.
- Delete a single record by GUID when you know it is safe (delete is irreversible — verify first with `read`).
- Link or unlink two records through an N:N many-to-many relationship without touching the intersect entity directly.
- Fix a single record found by `search_records`/`execute_fetchxml` instead of running a bulk job.

## Notes

- Every action except `create` requires a `record_id` GUID. Omit it on `create`. Supply `fields_json` for `create` and `update`. For `associate` and `disassociate`, pass `related_entity_name`, `related_record_id`, and `relationship_name` together.
- `delete` is irreversible — no confirmation gate is built in, so verify the record with `action='read'` first and consider dry-run mode.
- In dry-run mode, mutations return a `[DryRun]` summary with `status: "not_executed"` and perform no writes. Both `read` and `list_solutions` continue to return their usual results.
- Entity and related-entity names resolve Display Name first, then logical name; ambiguous `fields_json` keys (e.g. two fields with the same display name) return candidate matches — re-call with the logical name.
- Record changes are live immediately — no publish is needed for data operations.
- For bulk creation or updates of many records, use `upsert_records` instead; this tool is one record per call.

## Solution membership

| Action | Arguments and behavior |
|---|---|
| `create` | Supply `fields_json` and optionally `solution_name` to create a supported component in an unmanaged solution. Examples include connection references, cloud flows (`workflow`), and security roles. |
| `add_to_solution` | Supply `entity_name`, `record_id`, and `solution_name` to add an existing record to an unmanaged solution without automatically including dependencies. |
| `remove_from_solution` | Supply the same arguments to remove the membership. The underlying record remains in Dataverse. |
| `list_solutions` | Supply `entity_name` and `record_id` to list the record's managed and unmanaged solution memberships. |
| `add_solution_component` | Supply `record_id` (the component's record GUID or metadata ID), `component_type`, and `solution_name` to attach an existing unmanaged component. |

`add_to_solution`, `remove_from_solution`, and `list_solutions` support `connectionreference`, `workflow`, and `role`. Use the unmanaged solution's unique name or display name for `solution_name`.

List the solutions containing a connection reference.

```json
{
  "action": "list_solutions",
  "entity_name": "connectionreference",
  "record_id": "00000000-0000-0000-0000-000000000001"
}
```

To add the record to an unmanaged solution, use `action: "add_to_solution"` and add `solution_name` to those arguments. To remove that membership, use `action: "remove_from_solution"` with the same arguments.

### Add a component by type

Use `add_solution_component` for a component identified by a name such as `workflow`, `Connection Reference`, `role`, or `Global Option Set`, or by a numeric `typeId` from `get_solution_components`. Use `29` for a workflow and `20` for a role. Dynamic IDs such as the connection reference type can vary by environment. Omit `entity_name`.

```json
{
  "action": "add_solution_component",
  "record_id": "00000000-0000-0000-0000-000000000001",
  "component_type": "Connection Reference",
  "solution_name": "contoso_customizations"
}
```

The action accepts custom unmanaged target solutions. `Default`, `Active`, and managed targets are rejected. The tool verifies that the component exists and is unmanaged. For workflows, roles, and connection references it checks the source record. For other component types it requires an existing solution membership and rejects any managed membership. `AddSolutionComponentRequest` attaches only the requested component. Dry-run returns the resolved `componentType` and `solutionName` with `status: "not_executed"`.

## Example

```json
{
  "action": "update",
  "entity_name": "account",
  "record_id": "cef0cf0f-d6a2-f111-aaac-000d3a3ae456",
  "fields_json": "{\"revenue\": 75000, \"numberofemployees\": 40, \"primarycontactid\": \"8b1cdfc5-2f9e-f111-b8dd-6045bd05941e\"}"
}
```

## Output

Success returns structured JSON (`CrudResult`) with `action`, `entity`, `id`, and `status`. `create` and `update` return `fieldsUpdated`. `read` returns formatted values in `fields`.

`add_to_solution` and `add_solution_component` return `status: "added_to_solution"`. The latter also returns the resolved `componentType` and the solution's unique name in `solutionName`. `remove_from_solution` returns `status: "removed_from_solution"`. `list_solutions` returns `status: "listed"` and a `solutions` array with the identifier, unique name, display name, version, managed flag, and publisher for each membership. An empty array means the record has no memberships in the result.

## Prompt Examples

- "Show me how to use `manage_record` to create a new account with a name, revenue, and primary contact."
- "Use `manage_record` to read the account record cef0cf0f-d6a2-f111-aaac-000d3a3ae456 and then update its phone number."
- "Check the contact record with `manage_record` and summarize what I should do next before deleting it."

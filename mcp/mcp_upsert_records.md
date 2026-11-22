## Summary

| Field | Value |
|---|---|
| Tool name | `upsert_records` |
| MCP title | `Create or update multiple records in parallel` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/UpsertRecordsTool.cs` |
| Last verified | `2026-11-22` |

## MCP Tool Description (Exact)

```text
Bulk create or upsert up to 5000 Dataverse records in parallel from inline JSON, a .json file or a .csv file. Partial failures do not roll back successful records. Use manage_record for single-record CRUD.

records_json accepts inline JSON arrays (logical field names), .json file paths, or .csv file paths — CSV headers accept Display Names or logical names; unresolvable headers are skipped with a per-item warning. Field syntax: polymorphic lookups use field@targetentity (e.g. 'customerid@account'); activity party fields (to/from/cc/bcc/requiredattendees/organizer/customers/resources) are a JSON array of {"id":"<guid>","type":"<entity>"} — a single object is auto-wrapped; do NOT supply participationtypemask. Read docs://data_operations_guide for field formats and batch details.

Per-record mode: without primary key (<entity>id) and without key_fields, runs CreateRequest (Dataverse generates GUID and stamps shared importSequenceNumber); with primary key (<entity>id as GUID), runs UpsertRequest with Entity(logicalName, id) to create with that exact GUID or update if it exists; with key_fields (comma-separated or JSON array of alternate key columns), runs UpsertRequest using KeyAttributeCollection. Statecode and statuscode accept integer values or labels; non-active states/status reasons are applied via a follow-up parallel ExecuteMultiple UpdateRequest batch (check each item's stateUpdate and top-level stateUpdated).

Pure-create records are stamped with a shared importsequencenumber so the batch can be queried and bulk-deleted as a unit; the value is returned as importSequenceNumber and an explicitly supplied value wins for that record. bypass_custom_logic skips custom sync/async plugins/workflows and requires System Administrator.

WHEN TO USE:
- Seed or migrate many records at once (accounts, contacts, tasks) or import from CSV
- Bulk update existing records by primary key GUID or alternate key (key_fields)
- Pipe generate_demo_data output (.json) into records_json
- High-throughput parallel creates/upserts (server hints concurrency when max_parallelism=0)

RELATED TOOLS:
- generate_demo_data → produce JSON to pipe into records_json
- manage_record → single-record create/update/delete/associate/disassociate
- search_records / execute_fetchxml → verify created or updated records
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name (Display Name resolved first). |
| `records_json` | `string` | No | `""` | Inline JSON array, .json file path, or .csv file path. Max 5000 records. |
| `max_parallelism` | `integer` | No | `0` | Concurrent requests. 0 = server hint. Clamped 1-52. Use 1-2 for on-prem. |
| `bypass_custom_logic` | `boolean` | No | `false` | Bypass custom sync+async plugins/workflows (BypassBusinessLogicExecution=CustomSync,CustomAsync). Default false. Requires System Administrator role; rejected early otherwise. Use for bulk data load where plugins would slow/block creates or updates. |
| `key_fields` | `string` | No | `""` | Optional alternate key column(s) for UpsertRequest: comma-separated names or JSON array of strings (e.g. 'accountnumber' or '["accountnumber","emailaddress1"]'). Default empty. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Entity Display Name or logical name (Display Name resolved first).",
      "type": "string",
      "default": ""
    },
    "records_json": {
      "description": "Inline JSON array, .json file path, or .csv file path. Max 5000 records.",
      "type": "string",
      "default": ""
    },
    "max_parallelism": {
      "description": "Concurrent requests. 0 = server hint. Clamped 1-52. Use 1-2 for on-prem.",
      "type": "integer",
      "default": 0
    },
    "bypass_custom_logic": {
      "description": "Bypass custom sync+async plugins/workflows (BypassBusinessLogicExecution=CustomSync,CustomAsync). Default false. Requires System Administrator role; rejected early otherwise. Use for bulk data load where plugins would slow/block creates or updates.",
      "type": "boolean",
      "default": false
    },
    "key_fields": {
      "description": "Optional alternate key column(s) for UpsertRequest: comma-separated names or JSON array of strings (e.g. 'accountnumber' or '[\"accountnumber\",\"emailaddress1\"]'). Default empty.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `data_operations_guide` | `docs://data_operations_guide` | `text/markdown` | The tool description says to read docs://data_operations_guide for field value formats (polymorphic lookups, activity party arrays) and batch details. |

## When To Use

- Seed many records in one shot: up to 5000 accounts, contacts, or tasks from an inline JSON array, a .json file, or a .csv export.
- Bulk update or migrate records with preserved primary key GUIDs (`<entity>id`) or alternate keys (`key_fields`) using `UpsertRequest`.
- Create or upsert records into inactive states/status reasons (`statecode` / `statuscode` as integers or labels) with automatic two-step state transition updates.
- Pipe the `.demo.json` file produced by `generate_demo_data` straight into `records_json` to import demo data into Dataverse.
- Import a CSV whose headers are entity Display Names or logical names — picklist labels and lookup names in cells are resolved to option values and GUIDs automatically.
- Run a high-throughput bulk load where custom sync/async plugins or workflows would slow or block creates/updates, using `bypass_custom_logic=true`.

## Notes

- Not transactional: records are sent in ~100-record ExecuteMultiple chunks with ContinueOnError, so successes stay committed when some records fail; each item is reported as `created`, `updated`, or `failed` with its error, and nothing is rolled back.
- Per-record mode: without `<entity>id` and `key_fields`, sends `CreateRequest`; with `<entity>id`, sends `UpsertRequest` using `Entity(logicalName, id)`; with `key_fields`, sends `UpsertRequest` using `KeyAttributeCollection`.
- Pure-create records are auto-stamped with a shared `importsequencenumber` (computed as max(999990, maxInTable+1)) so the whole batch can be queried and bulk-deleted as a unit; an explicitly supplied value wins for that record.
- `statecode` and `statuscode` accept integer values or labels in JSON/CSV. Records requiring a non-active state or status reason have `statecode`/`statuscode` separated from step 1 and applied in a follow-up parallel `UpdateRequest` batch (`stateUpdated` and per-item `stateUpdate`).
- `bypass_custom_logic=true` is rejected early unless the calling user holds the System Administrator role (`prvBypassCustomBusinessLogic`); with bypass off, the result carries a warning that the option exists.
- `max_parallelism` is clamped to 1-52; `0` uses the server's `x-ms-dop-hint` (a default-parallelism notice is added to `warnings`). Use 1-2 for on-prem deployments.
- CSV mode fast-fails the whole file on ambiguous or duplicate field mappings; unresolvable headers are skipped with per-item warnings. Input files are only read, never deleted.
- Dry-run mode returns a `[DryRun]` preview (`total`, `parallelism`, `inputFormat`, pending `stateUpdate`, and `importSequenceNumber` for pure creates) without modifying any records.

## Example

```json
{
  "entity_name": "account",
  "records_json": "[{\"accountnumber\":\"ACC-001\",\"name\":\"Contoso Ltd\",\"telephone1\":\"+84 901 100 101\",\"revenue\":250000.00},{\"accountnumber\":\"ACC-002\",\"name\":\"Fabrikam Inc\",\"telephone1\":\"+84 901 100 102\",\"revenue\":500000.00,\"statecode\":\"Inactive\"}]",
  "key_fields": "accountnumber",
  "max_parallelism": 4
}
```

## Output

Success returns structured JSON (`BatchCreateResult`) with `entity`, `total`, `succeeded`, `created`, `updated`, `failed`, `stateUpdated`, `durationSeconds`, `parallelism`, `inputFormat`, `warnings[]`, `items[]` (per-record `index`/`id`/`status`/`error`/`stateUpdate`), and `importSequenceNumber` (when pure-create records are present); the summary's first line is `[Success]` when all records succeeded, `[Partial]` when some failed. Errors return `[Error]` text with a `[Hint]` (missing parameters, invalid `key_fields`, non-admin bypass, oversized batch, file not found) and ambiguous entity names return `EntityMatches` candidates.

## Prompt Examples

- "Show me how to use `upsert_records` to seed 200 contact records from a CSV export."
- "Use `upsert_records` to update existing account records by `accountid` or alternate key `accountnumber`."
- "Use `upsert_records` to import the demo JSON file that generate_demo_data just produced."
- "Check the partial-failure result of `upsert_records` for my account batch and summarize what I should do next."

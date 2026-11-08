## Summary

| Field | Value |
|---|---|
| Tool name | `create_records` |
| MCP title | `Create multiple records in parallel` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/CreateRecordsTool.cs` |
| Estimated token count | `~789 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Bulk create up to 5000 Dataverse records in parallel from inline JSON, a .json file or a .csv file. Partial failures do not roll back successful records. Use manage_record for single-record CRUD.

records_json accepts inline JSON arrays (logical field names), .json file paths, or .csv file paths — CSV headers accept Display Names or logical names; unresolvable headers are skipped with a per-item warning. Field syntax: polymorphic lookups use field@targetentity (e.g. 'customerid@account'); activity party fields (to/from/cc/bcc/requiredattendees/organizer/customers/resources) are a JSON array of {"id":"<guid>","type":"<entity>"} — a single object is auto-wrapped; do NOT supply participationtypemask. Read docs://data_operations_guide for field formats and batch details.

Records are stamped with a shared importsequencenumber so the batch can be queried and bulk-deleted as a unit; the value is returned as importSequenceNumber and an explicitly supplied value wins for that record. bypass_custom_logic skips custom sync/async plugins/workflows and requires System Administrator.

WHEN TO USE:
- Seed many records at once (accounts, contacts, tasks) or import from CSV
- Pipe generate_demo_data output (.json) into records_json
- High-throughput parallel creates (server hints concurrency when max_parallelism=0)

RELATED TOOLS:
- generate_demo_data → produce JSON to pipe into records_json
- manage_record → single-record create/update/delete/associate/disassociate
- search_records / execute_fetchxml → verify created records
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name (Display Name resolved first). |
| `records_json` | `string` | No | `""` | Inline JSON array, .json file path, or .csv file path. Max 5000 records. |
| `max_parallelism` | `integer` | No | `0` | Concurrent requests. 0 = server hint. Clamped 1-52. Use 1-2 for on-prem. |
| `bypass_custom_logic` | `boolean` | No | `false` | Bypass custom sync+async plugins/workflows (BypassBusinessLogicExecution=CustomSync,CustomAsync). Default false. Requires System Administrator role; rejected early otherwise. Use for bulk data load where plugins would slow/block creates. |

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
      "description": "Bypass custom sync+async plugins/workflows (BypassBusinessLogicExecution=CustomSync,CustomAsync). Default false. Requires System Administrator role; rejected early otherwise. Use for bulk data load where plugins would slow/block creates.",
      "type": "boolean",
      "default": false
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
- Pipe the `.demo.json` file produced by `generate_demo_data` straight into `records_json` to import demo data into Dataverse.
- Import a CSV whose headers are entity Display Names or logical names — picklist labels and lookup names in cells are resolved to option values and GUIDs automatically.
- Run a high-throughput bulk load where custom sync/async plugins or workflows would slow or block creates, using `bypass_custom_logic=true`.

## Notes

- Not transactional: records are sent in ~100-record ExecuteMultiple chunks with ContinueOnError, so successes stay committed when some records fail; each item is reported as `created` or `failed` with its error, and nothing is rolled back.
- Every record is auto-stamped with a shared `importsequencenumber` (computed as max(999990, maxInTable+1)) so the whole batch can be queried and bulk-deleted as a unit; an explicitly supplied value wins for that record.
- `bypass_custom_logic=true` is rejected early unless the calling user holds the System Administrator role (`prvBypassCustomBusinessLogic`); with bypass off, the result carries an educational warning that the option exists.
- `max_parallelism` is clamped to 1-52; `0` uses the server's `x-ms-dop-hint` (a default-parallelism notice is added to `warnings`). Use 1-2 for on-prem deployments.
- CSV mode fast-fails the whole file on ambiguous or duplicate field mappings; unresolvable headers are skipped with per-item warnings. Input files are only read, never deleted.
- Dry-run mode returns a `[DryRun]` preview (total, parallelism, input format, batch importSequenceNumber) without creating any records.

## Example

```json
{
  "entity_name": "account",
  "records_json": "[{\"name\":\"Contoso Ltd\",\"telephone1\":\"+84 901 100 101\",\"revenue\":250000.00},{\"name\":\"Fabrikam Inc\",\"telephone1\":\"+84 901 100 102\",\"revenue\":500000.00}]",
  "max_parallelism": 4
}
```

## Output

Success returns structured JSON (`BatchCreateResult`) with `entity`, `total`, `succeeded`, `failed`, `durationSeconds`, `parallelism`, `inputFormat`, `warnings[]`, `items[]` (per-record `index`/`id`/`status`/`error`), and the shared `importSequenceNumber`; the summary's first line is `[Success]` when all records were created, `[Partial]` when some failed. Errors return `[Error]` text with a `[Hint]` (missing parameters, non-admin bypass, oversized batch, file not found) and ambiguous entity names return `EntityMatches` candidates.

## Prompt Examples

- "Show me how to use `create_records` to seed 200 contact records from a CSV export."
- "Use `create_records` to import the demo JSON file that generate_demo_data just produced."
- "Check the partial-failure result of `create_records` for my account batch and summarize what I should do next."

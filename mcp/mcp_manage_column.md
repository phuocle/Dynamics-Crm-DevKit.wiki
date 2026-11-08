## Summary

| Field | Value |
|---|---|
| Tool name | `manage_column` |
| MCP title | `Create or update a table column` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageColumnTool.cs` |
| Estimated token count | `~2231 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Dataverse columns: create or update is detected automatically. Create requires entity_name, attribute_type, display_name, solution_name; update identifies an existing column by logical_name. Attribute type is immutable.

For lookup/customer/choice types, autonumbers and formula cloning, use the parameter contracts and read docs://schema_tools_guide for detailed rules. Formula cloning is create-only: use the formulaDefinition reference returned by get_tables, never formula content. For statuscode use add_options/update_options/delete_options; statecode is read-only.

Names resolve Display Name first, then logical/schema name; ambiguous matches return candidates.

WHEN TO USE:
- Create a new attribute on an existing table (need attribute_type + display_name)
- Clone a PowerFx, Calculated, or Rollup column read by get_tables (CREATE only)
- Create/convert a string column to Autonumber or change its pattern/seed
- Update mutable metadata, format, required_level, and picklist options
- Add/rename/remove options on an existing picklist via add_options/update_options/delete_options

RELATED TOOLS:
- get_tables → discover entities and attribute logical names
- manage_table → create the table before its columns
- manage_relationship → 1:N / N:N relationships (lookup_target auto-creates 1:N)
- manage_choice → global option sets
- manage_record_file → file/image column data upload and download
- execute_webapi → raw Web API for endpoints not covered here
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Logical name (e.g. 'account'). |
| `logical_name` | `string` | No | `""` | Logical name of the existing attribute to update (e.g. 'new_priority'). For CREATE: optional lowercase override of logical name; if omitted derives from schema_name/display_name. Must start with publisher prefix. |
| `attribute_type` | `string` | No | `""` | string/memo/integer/bigint/decimal/money/float/boolean/datetime/lookup/customer/picklist/multipicklist/image/file. Required for CREATE. Ignored on UPDATE (immutable). |
| `display_name` | `string` | No | `""` | Required for CREATE. Optional on UPDATE — pass only to rename the display label. |
| `solution_name` | `string` | No | `""` | Required for CREATE. Resolves the publisher prefix and adds the attribute to the solution. |
| `description` | `string` | No | `""` | Optional column description. |
| `required_level` | `string` | No | `""` | Required level for the column. CREATE: always applied (None when omitted — NOT a Dataverse default). UPDATE: omit=keep current. |
| `max_length` | `integer` | No | `0` | string 1-4000 (def 100); memo 1-1048576 (def 2000); file KB (def 32768). |
| `min_value` | `number|null` | No | `null` | Numeric types: minimum value. |
| `max_value` | `number|null` | No | `null` | Numeric types: maximum value. |
| `precision` | `integer` | No | `-1` | decimal/money/float 0-10 (def 2; money max is 4). [update: omit=keep] |
| `format` | `string` | No | `""` | string: Text/Email/Url/Phone/TextArea/TickerSymbol/RichText. datetime: DateOnly/DateAndTime. integer: None/Duration/TimeZone/Language/Locale. |
| `behavior` | `string` | No | `""` | datetime: UserLocal (def)/DateOnly/TimeZoneIndependent. DateOnly forces DateOnly format. |
| `precision_source` | `integer` | No | `-1` | money: 0=Attribute (def), 1=Organization, 2=Currency. |
| `options` | `string` | No | `""` | picklist create: JSON array [{"label":"Low","value":100000000}]. Optional 'color' field: {"label":"Low","value":100000000,"color":"#808080"}. |
| `global_optionset_name` | `string` | No | `""` | picklist create: existing global option set. |
| `lookup_target` | `string` | No | `""` | lookup create: target entity. Comma-separated = polymorphic. |
| `lookup_relationship_name` | `string` | No | `""` | lookup: schema name. Auto if empty. |
| `true_label` | `string` | No | `""` | boolean true label (def 'Yes'). [update: omit=keep] |
| `false_label` | `string` | No | `""` | boolean false label (def 'No'). [update: omit=keep] |
| `add_options` | `string` | No | `""` | picklist update: JSON array — options to add. Optional 'color' field: {"label":"New","value":100000003,"color":"#FF0000"}. StatusType (statuscode): include 'state' field (statecode value, default 0): {"label":"Under Review","value":100000001,"state":0}. |
| `update_options` | `string` | No | `""` | picklist update: JSON array — options to rename. Optional 'color' field: {"label":"NewLabel","value":100000000,"color":"#FF0000"}. |
| `delete_options` | `string` | No | `""` | picklist update: JSON array of integer values to remove. |
| `is_audit_enabled` | `boolean|null` | No | `null` | Enable audit on this column. CREATE: pass to override Dataverse default (true). UPDATE: omit=null keeps current. |
| `is_valid_for_advanced_find` | `boolean|null` | No | `null` | Show column in Advanced Find. CREATE: pass to override Dataverse default (true). UPDATE: omit=null keeps current.) |
| `is_secured` | `boolean|null` | No | `null` | Enable field-level security. CREATE: pass to override Dataverse default (false). UPDATE: omit=null keeps current. |
| `is_sortable` | `boolean|null` | No | `null` | Make column sortable in views. CREATE: pass to override Dataverse default (true, when supported by the attribute type). UPDATE: omit=null keeps current. |
| `default_value` | `string` | No | `""` | picklist/boolean create or update: default option value. Picklist: one integer matching an option. Boolean: 'true'/'false' or '1'/'0'. Omit on update to keep current; unsupported for multipicklist. |
| `schema_name` | `string` | No | `""` | SchemaName for the new column (e.g. 'devkit_InvoiceLineId'). If provided, used AS-IS as SchemaName (skip auto-derive from display_name). Caller responsible for casing. Create only — ignored on update. Must start with the publisher prefix. |
| `formula_definition` | `string` | No | `""` | Create-only formula clone reference returned by get_tables, exactly `source_table_logical_name:source_column_logical_name` (for example `account:new_total`). Pass it unchanged; the server retrieves and rewrites the source formula directly. Omit it and pass formula_source_type only to create an empty formula column. |
| `formula_source_type` | `string` | No | `""` | Create only. Use powerfx, calculated, or rollup only when creating an empty formula column without formula_definition. Clone mode derives the kind from the referenced source column. |
| `can_store_full_image` | `boolean|null` | No | `null` | image only. CREATE: true = store the full-sized image (default false). UPDATE: omit = keep current. |
| `auto_number_format` | `string` | No | `""` | Autonumber pattern for string columns, e.g. 'TKT-{SEQNUM:5}-{RANDSTRING:3}'. Placeholders: {SEQNUM:n} (n>=1, minimum zero-padded length), {RANDSTRING:n} (1-6), {DATETIMEUTC:format}. CREATE: sets the pattern; UPDATE: changes it (omit = keep current). format must be Text. Validated client-side — Dataverse only rejects bad patterns at record-save time. |
| `clear_auto_number` | `boolean|null` | No | `null` | string UPDATE only: true removes the autonumber pattern, turning the column back into plain text. Mutually exclusive with auto_number_format. |
| `auto_number_seed` | `integer|null` | No | `null` | Autonumber seed (>=1; Dataverse default sequence starts at 1000). String autonumber columns only. Executed via SetAutoNumberSeed after the metadata create/update succeeds. Environment-only: NOT carried in solutions. Omit to keep the current seed. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Logical name (e.g. 'account').",
      "type": "string",
      "default": ""
    },
    "logical_name": {
      "description": "Logical name of the existing attribute to update (e.g. 'new_priority'). For CREATE: optional lowercase override of logical name; if omitted derives from schema_name/display_name. Must start with publisher prefix.",
      "type": "string",
      "default": ""
    },
    "attribute_type": {
      "description": "string/memo/integer/bigint/decimal/money/float/boolean/datetime/lookup/customer/picklist/multipicklist/image/file. Required for CREATE. Ignored on UPDATE (immutable).",
      "type": "string",
      "default": ""
    },
    "display_name": {
      "description": "Required for CREATE. Optional on UPDATE — pass only to rename the display label.",
      "type": "string",
      "default": ""
    },
    "solution_name": {
      "description": "Required for CREATE. Resolves the publisher prefix and adds the attribute to the solution.",
      "type": "string",
      "default": ""
    },
    "description": {
      "description": "Optional column description.",
      "type": "string",
      "default": ""
    },
    "required_level": {
      "description": "Required level for the column. CREATE: always applied (None when omitted — NOT a Dataverse default). UPDATE: omit=keep current.",
      "type": "string",
      "default": ""
    },
    "max_length": {
      "description": "string 1-4000 (def 100); memo 1-1048576 (def 2000); file KB (def 32768).",
      "type": "integer",
      "default": 0
    },
    "min_value": {
      "description": "Numeric types: minimum value.",
      "type": [
        "number",
        "null"
      ],
      "default": null
    },
    "max_value": {
      "description": "Numeric types: maximum value.",
      "type": [
        "number",
        "null"
      ],
      "default": null
    },
    "precision": {
      "description": "decimal/money/float 0-10 (def 2; money max is 4). [update: omit=keep]",
      "type": "integer",
      "default": -1
    },
    "format": {
      "description": "string: Text/Email/Url/Phone/TextArea/TickerSymbol/RichText. datetime: DateOnly/DateAndTime. integer: None/Duration/TimeZone/Language/Locale.",
      "type": "string",
      "default": ""
    },
    "behavior": {
      "description": "datetime: UserLocal (def)/DateOnly/TimeZoneIndependent. DateOnly forces DateOnly format.",
      "type": "string",
      "default": ""
    },
    "precision_source": {
      "description": "money: 0=Attribute (def), 1=Organization, 2=Currency.",
      "type": "integer",
      "default": -1
    },
    "options": {
      "description": "picklist create: JSON array [{\"label\":\"Low\",\"value\":100000000}]. Optional 'color' field: {\"label\":\"Low\",\"value\":100000000,\"color\":\"#808080\"}.",
      "type": "string",
      "default": ""
    },
    "global_optionset_name": {
      "description": "picklist create: existing global option set.",
      "type": "string",
      "default": ""
    },
    "lookup_target": {
      "description": "lookup create: target entity. Comma-separated = polymorphic.",
      "type": "string",
      "default": ""
    },
    "lookup_relationship_name": {
      "description": "lookup: schema name. Auto if empty.",
      "type": "string",
      "default": ""
    },
    "true_label": {
      "description": "boolean true label (def 'Yes'). [update: omit=keep]",
      "type": "string",
      "default": ""
    },
    "false_label": {
      "description": "boolean false label (def 'No'). [update: omit=keep]",
      "type": "string",
      "default": ""
    },
    "add_options": {
      "description": "picklist update: JSON array — options to add. Optional 'color' field: {\"label\":\"New\",\"value\":100000003,\"color\":\"#FF0000\"}. StatusType (statuscode): include 'state' field (statecode value, default 0): {\"label\":\"Under Review\",\"value\":100000001,\"state\":0}.",
      "type": "string",
      "default": ""
    },
    "update_options": {
      "description": "picklist update: JSON array — options to rename. Optional 'color' field: {\"label\":\"NewLabel\",\"value\":100000000,\"color\":\"#FF0000\"}.",
      "type": "string",
      "default": ""
    },
    "delete_options": {
      "description": "picklist update: JSON array of integer values to remove.",
      "type": "string",
      "default": ""
    },
    "is_audit_enabled": {
      "description": "Enable audit on this column. CREATE: pass to override Dataverse default (true). UPDATE: omit=null keeps current.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "is_valid_for_advanced_find": {
      "description": "Show column in Advanced Find. CREATE: pass to override Dataverse default (true). UPDATE: omit=null keeps current.)",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "is_secured": {
      "description": "Enable field-level security. CREATE: pass to override Dataverse default (false). UPDATE: omit=null keeps current.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "is_sortable": {
      "description": "Make column sortable in views. CREATE: pass to override Dataverse default (true, when supported by the attribute type). UPDATE: omit=null keeps current.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "default_value": {
      "description": "picklist/boolean create or update: default option value. Picklist: one integer matching an option. Boolean: 'true'/'false' or '1'/'0'. Omit on update to keep current; unsupported for multipicklist.",
      "type": "string",
      "default": ""
    },
    "schema_name": {
      "description": "SchemaName for the new column (e.g. 'devkit_InvoiceLineId'). If provided, used AS-IS as SchemaName (skip auto-derive from display_name). Caller responsible for casing. Create only — ignored on update. Must start with the publisher prefix.",
      "type": "string",
      "default": ""
    },
    "formula_definition": {
      "description": "Create-only formula clone reference returned by get_tables, exactly `source_table_logical_name:source_column_logical_name` (for example `account:new_total`). Pass it unchanged; the server retrieves and rewrites the source formula directly. Omit it and pass formula_source_type only to create an empty formula column.",
      "type": "string",
      "default": ""
    },
    "formula_source_type": {
      "description": "Create only. Use powerfx, calculated, or rollup only when creating an empty formula column without formula_definition. Clone mode derives the kind from the referenced source column.",
      "type": "string",
      "default": ""
    },
    "can_store_full_image": {
      "description": "image only. CREATE: true = store the full-sized image (default false). UPDATE: omit = keep current.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "auto_number_format": {
      "description": "Autonumber pattern for string columns, e.g. 'TKT-{SEQNUM:5}-{RANDSTRING:3}'. Placeholders: {SEQNUM:n} (n>=1, minimum zero-padded length), {RANDSTRING:n} (1-6), {DATETIMEUTC:format}. CREATE: sets the pattern; UPDATE: changes it (omit = keep current). format must be Text. Validated client-side — Dataverse only rejects bad patterns at record-save time.",
      "type": "string",
      "default": ""
    },
    "clear_auto_number": {
      "description": "string UPDATE only: true removes the autonumber pattern, turning the column back into plain text. Mutually exclusive with auto_number_format.",
      "type": [
        "boolean",
        "null"
      ],
      "default": null
    },
    "auto_number_seed": {
      "description": "Autonumber seed (>=1; Dataverse default sequence starts at 1000). String autonumber columns only. Executed via SetAutoNumberSeed after the metadata create/update succeeds. Environment-only: NOT carried in solutions. Omit to keep the current seed.",
      "type": [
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
| `schema_tools_guide` | `docs://schema_tools_guide` | `text/markdown` | The tool description says to read docs://schema_tools_guide for the lookup/customer/choice parameter contracts, autonumber rules, and the column type matrix. |

## When To Use

- Add a new attribute (string, memo, number, money, datetime, picklist, lookup, customer, image, file...) to an existing table.
- Change mutable metadata of an existing column: display name, description, required level, min/max, precision, format, boolean labels, or the audit/advanced-find/secured/sortable flags.
- Create or convert a string column to Autonumber, or change its pattern and seed.
- Add, rename, or remove options on an existing picklist or statuscode column (`delete_options` for statuscode carries the linked statecode).
- Clone a Power Fx, Calculated, or Rollup column from the `formulaDefinition` reference returned by `get_tables`.

## Notes

- Mode is detected automatically: a `logical_name` that resolves to an existing attribute triggers UPDATE, otherwise the call is a CREATE (which requires `attribute_type` + `display_name` + `solution_name`). Attribute type is immutable — delete and recreate to change it.
- CREATE derives the logical/schema name from the display name (or uses `schema_name` AS-IS), requires the publisher prefix, adds the column to the solution, and publishes the entity.
- `auto_number_seed` runs via SetAutoNumberSeed after the metadata change succeeds and is environment-only (not carried in solutions); a seed failure becomes a warning, not a failed call. `clear_auto_number` is UPDATE-only and mutually exclusive with `auto_number_format`.
- An explicit `required_level` update is followed by a Web API PUT workaround because UpdateAttributeRequest does not persist RequiredLevel reliably.
- Option management: `statecode` is read-only (manage `statuscode` instead); `delete_options` removes option values permanently; `default_value` is limited to Picklist (integer) and Boolean and is rejected for multipicklist.
- Formula cloning is create-only — passing formula parameters against an existing column errors; ambiguous Display Names return candidates, and no-change updates return a "No changes specified" error. Dry-run previews the plan and reports the same early validation errors as live mode.

## Example

```json
{
  "entity_name": "account",
  "attribute_type": "string",
  "display_name": "Loyalty Code",
  "solution_name": "all_in_one",
  "auto_number_format": "LOY-{SEQNUM:5}"
}
```

## Output

Success returns structured JSON (`ManageColumnResult`) with `entityName`, `attributeName`, `attributeType`, `changes` (old → new per field), `optionsAdded`/`optionsRenamed`/`optionsDeleted`, `published`, and `warnings` (for example a failed seed); create summaries also report the footer with solution and seed info, prefixed `[Success]`. Errors return `[Error]` with a `[Hint]` covering unknown types, missing create fields, no-change updates, immutable conflicts, and entity/attribute-not-found.

## Prompt Examples

- "Show me how to use `manage_column` to add a required decimal Credit Limit column to Account."
- "Use `manage_column` to convert my reference-number text column into an autonumber."
- "Check the current picklist options of the category column with `manage_column` and summarize what I should do next."

## Summary

| Field | Value |
|---|---|
| Tool name | `generate_demo_data` |
| MCP title | `Generate demo data for an entity` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/GenerateDemoDataTool.cs` |
| Estimated token count | `~754 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Bogus-generated demo data for an entity → JSON file at {workspace}/.devkit/generate_demo_data/{entity}/ (workspace auto-resolved from MCP roots or server cwd) → pipe to create_records. from_date/to_date REQUIRED (ISO 8601, ask user, never infer). Auto-selects creatable fields with smart mapping (email→Email, telephone→Phone…) and overriddencreatedon. Lookups: real GUIDs auto-fetched; polymorphic uses 'field@entity'.

WHEN TO USE:
- Generate demo/test data for an entity → pipe to create_records
- Reproducible runs (fix seed); rotate lookups/enums via field_overrides 'in'
- Pin specific FK values across all rows via field_overrides 'eq'

RELATED TOOLS:
- create_records → import generated JSON into Dataverse
- get_tables → discover entity fields before generating
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `entity_name` | `string` | No | `""` | Entity logical name (e.g., 'account'). |
| `from_date` | `string` | No | `""` | ISO 8601, e.g. '2026-01-01'. NEVER infer — ask user. |
| `to_date` | `string` | No | `""` | ISO 8601, e.g. '2026-04-30'. Must be >= from_date. |
| `count` | `integer` | No | `10` | 1-500. |
| `fields` | `string` | No | `""` | Comma-separated logical names (Display Names also resolve). Empty = auto-select creatable. |
| `seed` | `integer` | No | `0` | 0 = random; non-zero = reproducible. |
| `field_overrides` | `string` | No | `""` | JSON array of {logicalname, operator, values[]}. Operators: 'eq' (pin the exact value on every row), 'in' (random pick per row), 'startswith' (value + random suffix), 'endswith' (random prefix + value; '@domain' gets a realistic username prefix), 'contains' (seniority prefix + value), 'regex' (phone-style generator: [0-9]{n} becomes n digit placeholders, not a match test). Example: [{"logicalname":"jobtitle","operator":"in","values":["CEO","CFO","CTO"]}]. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "entity_name": {
      "description": "Entity logical name (e.g., 'account').",
      "type": "string",
      "default": ""
    },
    "from_date": {
      "description": "ISO 8601, e.g. '2026-01-01'. NEVER infer — ask user.",
      "type": "string",
      "default": ""
    },
    "to_date": {
      "description": "ISO 8601, e.g. '2026-04-30'. Must be >= from_date.",
      "type": "string",
      "default": ""
    },
    "count": {
      "description": "1-500.",
      "type": "integer",
      "default": 10
    },
    "fields": {
      "description": "Comma-separated logical names (Display Names also resolve). Empty = auto-select creatable.",
      "type": "string",
      "default": ""
    },
    "seed": {
      "description": "0 = random; non-zero = reproducible.",
      "type": "integer",
      "default": 0
    },
    "field_overrides": {
      "description": "JSON array of {logicalname, operator, values[]}. Operators: 'eq' (pin the exact value on every row), 'in' (random pick per row), 'startswith' (value + random suffix), 'endswith' (random prefix + value; '@domain' gets a realistic username prefix), 'contains' (seniority prefix + value), 'regex' (phone-style generator: [0-9]{n} becomes n digit placeholders, not a match test). Example: [{\"logicalname\":\"jobtitle\",\"operator\":\"in\",\"values\":[\"CEO\",\"CFO\",\"CTO\"]}].",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Produce realistic Bogus-based demo/test rows for an entity and pipe the generated `.demo.json` into `create_records`.
- Build a reproducible dataset by fixing `seed`, or vary generated values per row with `field_overrides` (`in`, `eq`, `startswith`, `endswith`, `contains`, `regex`).
- Generate records inside a date window — `overriddencreatedon` is filled from `from_date`/`to_date` — for timeline or chart testing.
- Pin specific FK values across all rows (`operator: "eq"`) or rotate lookups/enums per row (`operator: "in"`).

## Notes

- `from_date` and `to_date` are mandatory and must never be inferred — ask the user; `to_date` must be >= `from_date` (ISO 8601).
- Nothing is written to Dataverse: the payload is saved to `{workspace}/.devkit/generate_demo_data/{entity}/{timestamp}.demo.json` (a `-2` suffix avoids overwrites); import happens via `create_records`.
- `count` is clamped to 1-500; for larger volumes call repeatedly (each run writes a new file) and import in batches.
- Auto-selection picks creatable fields only, skipping system/unsupported fields, with smart mapping (email → Email, telephone → Phone, money, names...); `ownerid` is included for user-owned entities when creatable.
- Lookups are filled with real GUIDs sampled from active target records (pool of up to 100 per target); polymorphic fields use `field@entity` keys; targets with no active records are skipped with a warning.
- `seed=0` uses a random seed (the actual seed is returned in the result); any non-zero seed reproduces the same dataset. Dry-run returns the generated payload inline as `[DryRun]` without writing the file.

## Example

```json
{
  "entity_name": "contact",
  "from_date": "2026-01-01",
  "to_date": "2026-04-30",
  "count": 25,
  "field_overrides": "[{\"logicalname\":\"jobtitle\",\"operator\":\"in\",\"values\":[\"CEO\",\"CFO\",\"CTO\"]}]"
}
```

## Output

Success returns structured JSON (`GenerateDemoDataResult`) with `entity`, `count`, `recordsGenerated`, `fieldsGenerated`, `fieldList`, `filePath` (the `.demo.json` to pipe into `create_records`), `seed`, `overridesApplied`, `lookupsSampled`, and `warnings[]`; the summary is `[Success] Generated N '<entity>' records — payload written (see filePath).` Generation warnings yield a `[Partial]` result. Errors return `[Error]` with a `[Hint]` for missing dates, `to_date` before `from_date`, `count` over 500, invalid `field_overrides` operators, or unresolvable entity names.

## Prompt Examples

- "Show me how to use `generate_demo_data` to create 50 opportunity records for testing a pipeline dashboard."
- "Use `generate_demo_data` to build a reproducible contact dataset, then import it with create_records."
- "Check the warnings returned by `generate_demo_data` for the case entity and summarize what I should do next."

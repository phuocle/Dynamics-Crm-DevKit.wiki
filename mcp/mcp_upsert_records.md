## Migrate from `upsert_records`

Use [`manage_data`](mcp_manage_data) with `resource="bulk"`. Set `action="upsert"` and `entity_name` for the target table. Each call accepts up to 5,000 rows. Supply either an inline array in `payload.records_json` or the path to a local JSON or CSV file in `payload.records_file_path`.

See the current tool page for request parameters, examples, and related resources. [Full MCP tool catalog](MCP-Tools)

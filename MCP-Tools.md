# DevKit MCP tools

DevKit exposes 14 tools through one MCP server. Run `devkit mcp --tools` for the installed catalog and `devkit mcp --setup-guide` for client configuration. [Connection routing, dry-run, and confirmation](cli-mcp)

## Current catalog

| Tool | Category | Estimated tokens | Purpose |
|---|---|---:|---|
| [`execute_webapi`](mcp_execute_webapi) | mutation | ~877 | Execute a raw Web API request |
| [`get_context`](mcp_get_context) | readonly | ~354 | Inspect connection identity, .env groups, or parse Dataverse URL |
| [`inspect_automation`](mcp_inspect_automation) | readonly | ~1282 | Inspect plugins, workflows, cloud flows, BPFs, business rules, and SDK messages |
| [`inspect_diagnostics`](mcp_inspect_diagnostics) | readonly | ~1105 | Inspect audit history, traces, system jobs, record access, POA, and health checks |
| [`inspect_metadata`](mcp_inspect_metadata) | readonly | ~1430 | Inspect tables, solution components, layers, dependencies, PCF controls, impact, or env diff |
| [`manage_admin`](mcp_manage_admin) | mutation | ~2795 | Manage Dataverse security roles, environment variables, organization settings, publishers, solutions, and publishing |
| [`manage_assets`](mcp_manage_assets) | mutation | ~931 | Manage Dataverse web resources and SSRS reports |
| [`manage_commanding`](mcp_manage_commanding) | mutation | ~1488 | Manage Dataverse classic ribbon buttons and modern command bar actions |
| [`manage_data`](mcp_manage_data) | mutation | ~2205 | Manage Dataverse records, bulk upserts and deletes, record files, deleted records, and demo data |
| [`manage_logic`](mcp_manage_logic) | mutation | ~1703 | Manage Dataverse Custom APIs, Power Fx functions, and automation state |
| [`manage_schema`](mcp_manage_schema) | mutation | ~3230 | Manage Dataverse tables, columns, relationships, alternate keys, and global choices |
| [`manage_ui`](mcp_manage_ui) | mutation | ~4190 | Manage Dataverse forms, views, charts, and model-driven apps |
| [`query_data`](mcp_query_data) | readonly | ~785 | Query Dataverse records (FetchXML, SQL, or Relevance Search) |
| [`read_instruction`](mcp_read_instruction) | readonly | ~352 | Read exact sections of the docs:// instruction guides |

Category comes from the tool’s MCP read-only annotation. A mutation-capable tool can also offer read actions. Token estimates use the minified protocol metadata length divided by four.

## Resources and prompts

The four `schema://` XML schemas are MCP resources read with `resources/read`. The 12 `docs://` instruction guides are not resources: each tool description ends with an index of the guide sections that tool uses, and [`read_instruction`](mcp_read_instruction) returns those sections when given both `name` and `section`. Run `devkit mcp --prompts` to list the built-in MCP playbooks.

| Prompt | Purpose |
|---|---|
| `debug_plugin_error` | Debug Dataverse plugin error end-to-end |
| `entity_erd` | Generate Mermaid ERD and schema summary |
| `impact_analysis` | Column or table impact analysis (Where-Used) |
| `pre_release_audit` | Pre-release solution audit and cross-env diff |
| `scaffold_mda_module` | Scaffold a Model-Driven App module |
| `security_troubleshoot` | Troubleshoot Dataverse user record access |

## Migrate from older tool names

Use the current tool and its selector together. Place resource-specific fields in `options` for inspection or `payload` for management when indicated by the current schema. For example, [`inspect_metadata`](mcp_inspect_metadata) reads one table with `{"resource":"tables","name":"account"}`.

| Former tool | Current tool | Selector and migration notes |
|---|---|---|
| `connection_list` | [`get_context`](mcp_get_context) | `action="connections"` · Omit env. |
| `parse_record_url` | [`get_context`](mcp_get_context) | `action="parse_url"` · Pass the URL or GUID in input. |
| `whoami` | [`get_context`](mcp_get_context) | `action="whoami"` · Omit action to use the default. |
| `get_plugins` | [`inspect_automation`](mcp_inspect_automation) | `resource="plugins"` · Put plugin filters and download preferences in options. |
| `get_workflows` | [`inspect_automation`](mcp_inspect_automation) | `resource="workflows"` · Use id for detail. Put resource-specific filters in options. |
| `get_flows` | [`inspect_automation`](mcp_inspect_automation) | `resource="flows"` · Use id with options.include_definition or options.action set to runs. |
| `get_business_process_flows` | [`inspect_automation`](mcp_inspect_automation) | `resource="bpfs"` · Use options.include_stages when needed. |
| `get_business_rules` | [`inspect_automation`](mcp_inspect_automation) | `resource="business_rules"` · Select a table with entity_name. |
| `get_messages` | [`inspect_automation`](mcp_inspect_automation) | `resource="messages"` · Put message-specific options such as include_custom_actions in options. |
| `get_audit_history` | [`inspect_diagnostics`](mcp_inspect_diagnostics) | `resource="audit"` · Use entity_name and record_id for record audit detail. |
| `get_plugin_trace_logs` | [`inspect_diagnostics`](mcp_inspect_diagnostics) | `resource="plugin_traces"` · Pass the trace GUID in record_id for detail. |
| `get_system_jobs` | [`inspect_diagnostics`](mcp_inspect_diagnostics) | `resource="system_jobs"` · Pass the job GUID in record_id for detail. |
| `get_tables` | [`inspect_metadata`](mcp_inspect_metadata) | `resource="tables"` · Use name for a single table and detail_level for output depth. |
| `get_solution_components` | [`inspect_metadata`](mcp_inspect_metadata) | `resource="solution_components"` · Pass the solution in name. |
| `get_custom_controls` | [`inspect_metadata`](mcp_inspect_metadata) | `resource="custom_controls"` · Use filter and resource-specific options for PCF discovery. |
| `manage_role` | [`manage_admin`](mcp_manage_admin) | `resource="role"` · Use target for role selection. |
| `manage_environment_variable` | [`manage_admin`](mcp_manage_admin) | `resource="env_var"` · Use target for variable selection. |
| `publish_customizations` | [`manage_admin`](mcp_manage_admin) | `resource="publish"` · Use target or payload selectors for targeted publishing. |
| `manage_report` | [`manage_assets`](mcp_manage_assets) | `resource="report"` · Open the report guide for SSRS and local RDL dataset actions. |
| `manage_webresource` | [`manage_assets`](mcp_manage_assets) | `resource="webresource"` · Pass file_path in payload when deploying a local file. |
| `manage_command` | [`manage_commanding`](mcp_manage_commanding) | `resource="command"` · Use this resource for explicitly modern command bar and Power Fx requests. |
| `manage_ribbon` | [`manage_commanding`](mcp_manage_commanding) | `resource="ribbon"` · Use this resource for generic or classic buttons and JavaScript actions. |
| `generate_demo_data` | [`manage_data`](mcp_manage_data) | `resource="demo"` · Use action generate or omit action. |
| `manage_record` | [`manage_data`](mcp_manage_data) | `resource="record"` · Use top-level entity_name and record_id with action-specific payload. |
| `upsert_records` | [`manage_data`](mcp_manage_data) | `resource="bulk"` · Use `action="upsert"` for up to 5,000 rows per call from inline JSON or a local JSON or CSV file. |
| `manage_record_file` | [`manage_data`](mcp_manage_data) | `resource="file"` · Use top-level entity_name and record_id with payload.column_name. |
| `manage_deleted_records` | [`manage_data`](mcp_manage_data) | `resource="deleted"` · Use actions list, detail, restore, status or turn. |
| `get_custom_apis` | [`manage_logic`](mcp_manage_logic) | `resource="custom_api"` · Use action list or detail. |
| `manage_custom_api` | [`manage_logic`](mcp_manage_logic) | `resource="custom_api"` · Use action to select list, detail, create, update or delete. |
| `manage_function` | [`manage_logic`](mcp_manage_logic) | `resource="function"` · Use actions list, detail, validate or invoke. |
| `manage_table` | [`manage_schema`](mcp_manage_schema) | `resource="table"` · Use inspect_metadata for discovery. Use enable_capabilities for supported one-way capabilities. |
| `manage_column` | [`manage_schema`](mcp_manage_schema) | `resource="column"` · Use entity_name to identify the table. |
| `manage_choice` | [`manage_schema`](mcp_manage_schema) | `resource="choice"` · Supply global choice options in payload. |
| `manage_relationship` | [`manage_schema`](mcp_manage_schema) | `resource="relationship"` · Use action create_1n, create_nn, update, delete, add_target or remove_target. |
| `manage_app` | [`manage_ui`](mcp_manage_ui) | `resource="app"` · Use payload.operations for updating app navigation. |
| `manage_chart` | [`manage_ui`](mcp_manage_ui) | `resource="chart"` · Use entity_name for table charts. |
| `manage_form` | [`manage_ui`](mcp_manage_ui) | `resource="form"` · Use payload.operations for incremental FormXML changes. Use resource dashboard for dashboards. |
| `manage_view` | [`manage_ui`](mcp_manage_ui) | `resource="view"` · See the current view actions, including copy and grid control binding. |
| `execute_fetchxml` | [`query_data`](mcp_query_data) | `mode="fetchxml"` · Pass FetchXML in query and use max_records and get_all for paging. |
| `execute_sql` | [`query_data`](mcp_query_data) | `mode="sql"` · Pass SQL SELECT in query and use max_records and get_all for paging. |
| `search_records` | [`query_data`](mcp_query_data) | `mode="search"` · Use mode search_status for index status. |

### Routes for previously overlapping operations

| Operation | Current tool and selector |
|---|---|
| Change organization auditing | [`manage_admin`](mcp_manage_admin) with `resource="audit"` and `action="set_org"` |
| Change the search index setting for a table | [`manage_admin`](mcp_manage_admin) with `resource="search_index"` and `action="set_table"` |
| Change auditing on an existing table or column | [`manage_admin`](mcp_manage_admin) with `resource="audit"` and `action="set_table"` or `"set_column"` |
| Create or remove an alternate key, including a single-column key | [`manage_schema`](mcp_manage_schema) with `resource="key"` and `action="create"` or `"delete"` |
| Manage system dashboards | [`manage_ui`](mcp_manage_ui) with `resource="dashboard"` |

Set dry-run at server startup. See [connection policy](cli-mcp#dry-run-and-confirmation) when migrating a request that supplied a per-call dry-run flag.

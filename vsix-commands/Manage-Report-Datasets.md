# Manage Report Datasets

Right-click an `.rdl` file in Solution Explorer and select **DynamicsCrm.DevKit → Manage Datasets...** to create, inspect, update, or delete local report datasets.

This command is available in the main VSIX and targets organization-owned Dataverse Fetch reports that use the `Dynamics365` data source and `MSCRMFETCH` provider. It edits the local RDL only. Deploying the report to Dataverse remains a separate **Deploy Report** or **Deploy New Report** step.

## FetchXML editor

The dialog accepts direct FetchXML only. It supports root and recursively nested `link-entity` projections, aggregate and group-by queries, and `<all-attributes/>`. Every `link-entity`, including links used only for filtering, must have an explicit unique alias. Missing or duplicate aliases fail validation instead of being generated automatically.

**Validate & Refresh Fields** resolves Dataverse metadata and builds the RDL field contract from the FetchXML projection. It does not infer fields from returned rows, so a filter that matches no records or a Dataverse column whose value is null does not remove the field. Numeric, date, Boolean, option, and lookup projections receive the same typed companion fields used by the Fetch report extension where supported.

FetchXML tokens such as `@para1` are discovered recursively and mapped to dataset query parameters and report parameters. Parameterized filters are removed only from the validation probe; the original FetchXML remains the dataset command text.

## Optional pre-filtering

Pre-filtering is disabled by default for a new dataset. Enable it in the **Pre-filter** tab, then choose the root entity and/or linked entities. Each selected entity has its own editable `CRM_` parameter name. The command updates the FetchXML prefilter attributes, dataset query parameter, hidden report parameter with a default `<all-attributes/>` FetchXML value, parameter layout, and the existing Dynamics report-filter block when present.

When pre-filtering is removed, dataset-owned query artifacts are removed. Report-level artifacts are retained when safe ownership cannot be proven, and the dialog reports a warning.

## Safe local editing

Add, update, and delete operations modify an in-memory working copy until **Save** is selected. Updating a dataset warns before projected fields are removed. Deleting a referenced dataset lists the detected RDL dependency paths and defaults to cancellation.

Save is blocked when the RDL has changed outside the dialog. Before atomic replacement, the command creates a timestamped backup under the solution's `.devkit/manage_report/backups` folder, or under the RDL directory when a solution folder is unavailable. The original encoding, byte-order mark, XML declaration, and newline style are preserved where possible.

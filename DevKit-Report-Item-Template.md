# DevKit Report Item Template

The **DevKit Report** item template creates a Dynamics 365/Dataverse report directly inside a Reporting Services project (`.rptproj`). It opens the standard DynamicsCrm.DevKit connection and entity-selection dialog, then generates an `.rdl` file from the built-in DevKit report template.

## Requirements

* DynamicsCrm.DevKit VSIX installed in Visual Studio.
* Microsoft Reporting Services Projects installed and the `.rptproj` loaded successfully.
* Access to the target Dynamics 365/Dataverse environment.

## Create a report

1. Open a Reporting Services project (`.rptproj`).
2. Right-click the report project or its **Reports** node, then select **Add > New Item...**.
3. Select the **DynamicsCrm.DevKit** category.
4. Select the single **DevKit Report** item.
5. Enter the required `.rdl` file name and select **Add**.
6. Connect to Dynamics 365/Dataverse and select an entity.
7. Confirm the dialog. DevKit creates the report, adds it to the project, and opens it in Report Designer.

The file name entered in Visual Studio controls the generated report file name. The selected entity controls the dataset and filtering metadata inside the report.

## Generated report values

DevKit reads its embedded `ReportTemplate.rdl` and updates the XML with values from the active environment and selected entity.

| Area | Generated value |
|---|---|
| Data source | Environment URL and organization unique name |
| Report settings | `CRM_URL`, `CRM_UILanguageId`, and report language |
| Data source identity | A new `DataSourceID` |
| Entity metadata | Logical name, schema name, primary ID, and primary name fields |
| Dataset | FetchXML entity and selected fields |
| Automatic prefilter | `CRM_Filtered{SchemaName}` query/report parameters |
| Dynamics filter | Matching `MSCRM` report-filter metadata |

The generator edits the RDL and embedded FetchXML as structured XML. It does not perform an unsafe global string replacement.

## File and cancellation behavior

* DevKit accepts `.rdl` report names and avoids creating a duplicated `.rdl.rdl` extension.
* An existing file is never overwritten.
* Canceling the entity dialog does not leave a file or project item behind.
* If generation, project insertion, or opening Report Designer fails, DevKit rolls back the newly created file.

## Project scope

**DevKit Report** is registered only for the Reporting Services project type. It must appear under **DynamicsCrm.DevKit** in Add New Item for a `.rptproj`, and it must not appear in the Add New Item catalog of a C# project.

Reporting Services Projects owns a separate Add New Item catalog and is not a standard C# project system. For compatibility, DynamicsCrm.DevKit uses the legacy Visual Studio catalog contract:

```text
.rptproj Add New Item
  -> registered TemplateDirs entry for the report project GUID
  -> DevKitReportItems.vsdir
  -> DevKitReport.vsz
  -> ReportItemWizard (IDTWizard)
  -> entity dialog + ReportTemplateBuilder
  -> generated .rdl
```

The folder `ItemTemplates/CSharp/18.ReportItemTemplate` is therefore an asset container, not an MSBuild item-template project. It directly contains only the `.vsdir`, `.vsz`, and `.ico` files required by the Reporting Services catalog. It deliberately has no `.csproj` or `.vstemplate` payload, preventing the report item from leaking into C# projects. During VSIX packaging, the three catalog files are isolated under an internal `ReportProject` directory so the report catalog does not scan the C# item-template archives.

## Troubleshooting

### The DynamicsCrm.DevKit category is missing

Confirm that both DynamicsCrm.DevKit and Microsoft Reporting Services Projects are installed, then close and reopen Visual Studio. Open Add New Item from the `.rptproj` or its **Reports** node rather than from another project type.

### Visual Studio reports “Invalid at the top level of the document”

This indicates that Visual Studio is using an obsolete or incomplete wizard registration. Close all Visual Studio instances, reinstall the latest DynamicsCrm.DevKit VSIX, then reopen the report project.

### DevKit Report appears in a C# project

An obsolete VSIX build still contains the removed modern `.vstemplate` payload. Close Visual Studio, uninstall the old extension, install the latest VSIX, and restart Visual Studio.

### The report is created but cannot be opened

Verify that Microsoft Reporting Services Projects can create and open a native **Report** item in the same project. If the native item also fails, repair or update the Reporting Services Projects extension first.

## Related pages

* [Item Templates](Item-Templates)
* [Report Project Template](Report-Project-Template)
* [New Report](New-Report)
* [Manage Report Datasets](Manage-Report-Datasets)
* [Mapping Report](Mapping-Report)

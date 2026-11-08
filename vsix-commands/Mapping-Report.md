Use this page when DynamicsCrm.DevKit asks you to map a local report file (`.rdl`) to an existing Dataverse report.

The mapping dialog appears when the selected local `.rdl` file is ready to deploy, but DevKit cannot infer an existing report from the current solution configuration.

## What The Mapping Does

The selected Dataverse report is saved into `DynamicsCrm.DevKit.Config.json` for the current local file. After that, DevKit can deploy the same local file to the same Dataverse report without asking again.

## Fields

| Field | Description |
|---|---|
| File | The local `.rdl` file being deployed. Read-only. |
| Report | Existing Dataverse report that should receive the selected local file content. DevKit pre-filters reports whose file name or report name matches the local file name. |
| OK | Saves the mapping and continues the deploy action. |
| Cancel | Closes the dialog without changing the mapping. |

## Recommended Naming

Keep the Dataverse report file name aligned with the local file name:

| Local file | Dataverse report |
|---|---|
| `Top10Account.rdl` | `Top10Account.rdl` |
| `Account Of My Country.rdl` | `Account Of My Country.rdl` |

## Related

* [New Report](New-Report)
* [Report Project Template](Report-Project-Template)
* [CLI downloadreport command](cli-downloadreport-deprecated) (deprecated — use `devkit report --type download`)
* [CLI uploadreport command](cli-uploadreport-deprecated) (deprecated — use `devkit report --type upload`)


Use this page when DynamicsCrm.DevKit asks you to create a new Dataverse report for the selected local `.rdl` file.

The dialog appears when no matching existing report is found or when the action is explicitly creating a new report mapping.

## Fields

| Field | Description |
|---|---|
| Report name | Name of the new Dataverse report. DevKit initializes this from the local file name. |
| Language | Provisioned language of the organization for the new report. |
| Solution | Dataverse solution where the new report will be added. |
| OK | Creates the report, adds it to the selected solution, saves the mapping, and continues the action. |
| Cancel | Closes the dialog without creating a new report. |

## Naming

Use the report display name; DevKit stores it with the `.rdl` extension as the report file name:

```text
Top10Account
Account Of My Country
```

Keep source paths stable. The mapping is stored by local file path in `DynamicsCrm.DevKit.Config.json`.

## Related

* [Mapping Report](Mapping-Report)
* [Report Project Template](Report-Project-Template)
* [CLI downloadreport command](cli-downloadreport-deprecated) (deprecated — use `devkit report --type download`)
* [CLI uploadreport command](cli-uploadreport-deprecated) (deprecated — use `devkit report --type upload`)


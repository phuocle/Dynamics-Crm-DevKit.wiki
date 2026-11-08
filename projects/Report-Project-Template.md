### Description
SSRS report project for Dataverse and model-driven apps.

## Visual Studio Display Name

`12. Report Project`

## Purpose

Use this template for FetchXML-based SSRS reports that are authored in Visual Studio and deployed to Dataverse.

Report design still depends on Visual Studio 2019-era Dynamics 365 Report Authoring tooling. For a Visual Studio context-menu upload option, install the lightweight `DynamicsCrm.DevKit.2019` VSIX from [GitHub Releases](https://github.com/phuocle/Dynamics-Crm-DevKit/releases). It is not published to Visual Studio Marketplace and only supports uploading existing `.rdl` files to existing Dataverse reports.

## Generated Files

| File | Purpose |
|---|---|
| `ReportTemplate.rdl` | Starter report definition. |
| `download.reports.bat` | Downloads reports from Dataverse. |
| `upload.reports.bat` | Uploads reports to Dataverse. |
| `README.md` | Project-local notes generated from the template. |

## Requirements

- SQL Server Data Tools.
- Microsoft Reporting Services Projects extension.
- Dynamics 365 Report Authoring Extension.
- DynamicsCrm.DevKit CLI.

## When To Use

- Build paginated reports for model-driven apps.
- Use FetchXML as the report data source.
- Upload or download report definitions through DevKit CLI.
- Optionally upload an `.rdl` from Visual Studio with the separate `DynamicsCrm.DevKit.2019` report upload VSIX.

## Related

- [CLI uploadreport command](cli-uploadreport-deprecated) (deprecated — use `devkit report --type upload`)
- [CLI downloadreport command](cli-downloadreport-deprecated) (deprecated — use `devkit report --type download`)
- [DynamicsCrm.DevKit.2019 Report Upload VSIX](DynamicsCrm.DevKit.2019-Report-Upload-VSIX)

### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```07. C# Report Project```

![Shared-Project-Template](images/projects/07.report.png)

### Project convention name

```[Name?].Report.rptproj```

### E.g.:
```
ABC.sln -> ABC.LuckyStart.Report.rptproj
ABC.DEF.sln -> ABCDEF.Report.rptproj
```

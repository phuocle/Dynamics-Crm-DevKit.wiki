Creates DevKit support files for a Visual Studio project.

## Visual Studio Display Name

`12. DevKit files`

## Purpose

Use this item template to add one DevKit support file at a time to an existing project, without creating a new project. The wizard asks you to pick the file, and the generated content is pre-wired to the environment you are connected to in the dialog.

## Wizard Dialog

| Field | Meaning |
|---|---|
| File | The support file to generate: |

| File choice | Generated files |
|---|---|
| `devkit.js` | `devkit.js` + `devkit.d.ts` — the JavaScript helper used by DevKit-generated web resource code. |
| `download.reports.bat` | CLI batch file that downloads reports from Dataverse. |
| `upload.reports.bat` | CLI batch file that uploads reports to Dataverse. |
| `download.webresources.bat` | CLI batch file that downloads web resources from Dataverse. |
| `deploy.datasource.bat` | CLI batch file that deploys data sources to Dataverse. |
| `Plugin-Managed-Identity.ps1` | `Plugin-Managed-Identity.ps1` + `Plugin-Managed-Identity-Config.json` + `Plugin-Managed-Identity.md` — plugin managed identity setup files. |

The batch files embed the current CLI connection arguments, so they run against the connected environment without extra configuration.

## When To Use

- Add the `devkit.js` helper to an existing web resource project.
- Add a single deployment or download batch file without regenerating a whole project.
- Add managed identity setup files for plugin development.

## Notes

- This template is named **DevKit files** in Visual Studio.
- Use **DevKit File Item Template** when linking to this page.
- Each file choice generates only the files listed for that choice.

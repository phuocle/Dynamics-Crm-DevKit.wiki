## Purpose

`devkit new-item` scaffolds a DevKit item such as LateBound, Plugin, or DataverseTest in an existing project. The `list` and `--help` modes work offline. Every CLI item creation connects to Dataverse first, including templates that read their inputs from local files.

## Syntax

```powershell
# inspect the command and list the template IDs
devkit new-item --help
devkit new-item list --plain

# late-bound entity class
devkit new-item --type LateBound --entity Account --project "Contoso.Shared"

# plugin step
devkit new-item --type Plugin --entity Account --message Update --stage PreOperation --name "PreAccountUpdate" --project "Contoso.Server"

# test an existing DevKit Server class
devkit new-item --type DataverseTest --project Contoso.DataverseTests --test-target Contoso.Server.OnUpdate --plain
```

## Options

| Option | Description | Example |
|---|---|---|
| `[list]` | List item templates without connecting to Dataverse. | `list` |
| `-h`, `--help` | Show command syntax, options, and examples. | `--help` |
| `--type` | Template ID from `devkit new-item list`. | `--type LateBound` |
| `--entity` | Entity schema name (e.g. `Account`) for entity-driven items. | `--entity Account` |
| `--name` | Class name, dialog name or report name. | `--name "PreAccountUpdate"` |
| `--message` | Dataverse message (e.g. `Update`, or a custom action/api name). | `--message Update` |
| `--stage` | Plugin stage: `PreValidation`, `PreOperation` or `PostOperation`. | `--stage PreOperation` |
| `--execution` | Execution mode: `Synchronous` or `Asynchronous`. | `--execution Synchronous` |
| `--order` | Execution order (default 1). | `--order 1` |
| `--template` | T4 template title from `DynamicsCrm.DevKit.Cli.json` (default: `Default`). | `--template Default` |
| `--t4` | Path to a custom `.tt` file for supported item types. | `--t4 "Custom.tt"` |
| `--datasource` | Data source logical name (DataProvider item). | `--datasource "MyDataSource"` |
| `--test-target` | Full class name of the server component to test for `Test` or `DataverseTest`. | `--test-target Contoso.Server.OnUpdate` |
| `--language` | Language code (LCID) for ResourceString items (e.g. `1033`). | `--language 1033` |
| `--namespace` | Explicit namespace override for item templates. | `--namespace "Contoso.Shared.Entities"` |
| `--project` | Destination project name without its file extension. | `--project Contoso.Shared` |
| `--out` | Output directory. Defaults to the project directory. Relative paths start at the working directory. | `--out "Contoso.Shared/Entities"` |
| `--plain` | Print plain text and disable scaffold prompts. | `--plain` |

## Connection

Use explicit connection options or the project `.env`. Generated `BatFile` utility scripts use the project `.env` at runtime when the scaffold command was configured entirely through that file. Scaffolding works without `--json` or `--profile`. With redirected input or `--plain`, supply `--type`, `--project`, and any options required by the selected item. [Common CLI options](CLI-Commands#common-options)

## Item Template Catalog

| CLI row | Type (`--type`) | Uses Dataverse metadata | Description |
|---|---|---|---|
| 1 | `LateBound` | yes | Late-bound entity class (`{Entity}.cs` + `{Entity}.generated.cs`) |
| 2 | `JsForm` | yes | Form JavaScript for an entity (`{Entity}.js` + `{Entity}.form.js` + `{Entity}.d.ts`) |
| 3 | `JsWebApi` | yes | WebApi JavaScript for an entity (`{Entity}.webapi.js` + `{Entity}.d.ts`) |
| 4 | `Plugin` | yes | Plugin step class (T4-generated, CrmPluginRegistration) |
| 5 | `CustomAction` | yes | Custom action handler class (T4-generated) |
| 6 | `CustomApi` | yes | Custom API handler class (T4-generated) |
| 7 | `Workflow` | yes | Custom workflow activity class (T4-generated) |
| 8 | `DataProvider` | yes | Virtual entity data provider CRUD classes (5 files, T4-generated) |
| 9 | `Test` | yes | Unit test class for a plugin/workflow (T4-generated) |
| 10 | `UiTest` | no | UI test class (Selenium, T4-generated) |
| 11 | `ResourceString` | yes | Entity resource strings (`{Entity}.{LanguageCode}.resx`) |
| 12 | `BatFile` | no | Utility files (deploy bats, devkit.js/.d.ts, plugin managed identity) |
| 13 | `TsForm` | yes | Form TypeScript for an entity (`{Entity}.ts` + `{Entity}.form.ts`) |
| 14 | `TsWebApi` | yes | WebApi TypeScript for an entity (`{Entity}.webapi.ts`) |
| 15 | `TsDialog` | yes | Dialog TypeScript for a dialog (`{Dialog}.ts` + `{Dialog}.dialog.ts`) |
| 16 | `JsDialog` | yes | Dialog JavaScript for a dialog (`{Dialog}.js` + `{Dialog}.dialog.js` + `{Dialog}.dialog.d.ts`) |
| 17 | `Report` | yes | SSRS report file from ReportTemplate.rdl with a FetchXml dataset |
| 18 | `DataverseTest` | no | Test class generated from a Server component referenced by a DataverseTest project |

The CLI catalog has 18 rows. Visual Studio's **17. C# Dataverse Test Class** corresponds to CLI row 18. Visual Studio exposes Report separately.

`DataverseTest` discovers targets from the destination DataverseTest project's references. Use `--test-target` with the full class name or, if the destination has no discoverable targets, supply `--name` for a starter test. Add `--name` to customize the class name for a selected target. For custom T4, use a named `--template` or a local `--t4` file. [C# Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)

## Related Pages

- [cli-new-project](cli-new-project) — scaffold DevKit project templates
- [Item-Templates](Item-Templates)

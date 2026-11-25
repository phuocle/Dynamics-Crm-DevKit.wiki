## Purpose

`devkit new-item` scaffolds one DevKit ITEM template (LateBound, Plugin, ...)
into the required `--project`. Split from the old combined `devkit new`
(removed) so the command owns exactly the arguments its templates take.
Every add connects to Dataverse first — like the VSIX wizard, the connection
happens before any item dialog opens.

## Syntax

```powershell
# show the item template catalog
devkit new-item list

# late-bound entity class
devkit new-item --type LateBound --entity Account --project "Contoso.Shared"

# plugin step
devkit new-item --type Plugin --entity Account --message Update --stage PreOperation --name "PreAccountUpdate" --project "Contoso.Server"

# test an existing DevKit Server class
devkit new-item --type DataverseTest --project Contoso.Tests --test-target Contoso.Server.OnUpdate
```

## Options

| Option | Description | Example |
|---|---|---|
| `[list]` | First positional argument — show the available item templates. | `list` |
| `--type` | Template type id — run `devkit new-item list` to see all types. | `--type LateBound` |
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
| `--project` | The project the item scaffolds into. Required. | `--project "Contoso.Shared"` |
| `--out` | Output directory (default: the project directory). | `--out "Entities"` |

## Connection

Item creation connects to Dataverse first. The `list` command displays the catalog without a connection. Connection priority follows the shared command base: explicit
arguments (`--auth`/`--url`/... or `--conn`) first, then the project `.env`
(`DEVKIT_*` keys — see [CLI-Commands](CLI-Commands)). A `.env`-only connection
behaves like the wizard's `UseProjectEnvironment` connections: the generated
`bat` utility files embed no connection arguments and pick the project `.env`
up at runtime.

No `--json`/`--profile` are required. When the terminal is interactive and a
required value is missing, the command prompts (like the VSIX dialog);
redirected or `--plain` runs fail with clear errors instead.

## Item Template Catalog

| # | Type (`--type`) | Connection | Description |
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

The Connection column indicates whether the template needs Dataverse metadata. The CLI connects before every item creation. `DataverseTest` discovers target types from project references on disk. Use a `DataverseTest` project as the destination. [C# Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)

## Related Pages

- [cli-new-project](cli-new-project) — scaffold DevKit project templates
- [Item-Templates](Item-Templates)

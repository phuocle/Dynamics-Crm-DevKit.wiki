**17. C# Dataverse Test Class** adds an MSTest class to a DataverseTest project. It discovers server classes through the project's references and uses the same built-in `DataverseTest.tt` in Visual Studio and the CLI.

## Visual Studio

Select the DataverseTest project or one of its source folders. Choose **Add → New Item → 17. C# Dataverse Test Class**. In the DevKit dialog, select a **Server class**, edit the suggested **Class** name if needed, and choose a **Template**. Select **OK** to generate the test. This dialog reads project references locally. [Dataverse Test Project Template](Dataverse-Test-Project-Template)

## CLI

The CLI lists this item at row 18. Select it by ID with `--type DataverseTest`. Run from the solution or test project directory with a configured Dataverse connection. The example assumes `Contoso.Server.OnUpdate` is a discoverable class in a Server project referenced by `Contoso.DataverseTests`.

```powershell
devkit new-item --type DataverseTest --project Contoso.DataverseTests --test-target Contoso.Server.OnUpdate --plain
```

Use the full class name with `--test-target`. The CLI derives the default test class and file name from the target and appends `Test`. Set `--name` to customize the name or to create a starter test when there are no discoverable targets.

`--out` selects a source folder inside the test project and defaults to its root. Exclude `bin`, `obj`, and linked directories. The namespace follows that folder unless you supply `--namespace`. Repeating the command for the same target and path leaves the file in place. If that path already belongs to a different target, choose another name or output folder. [new-item reference](cli-new-item)

## Generated tests

When the selected plugin follows the standard DevKit registration and guard pattern, the template creates `_00` to check stage, message, entity, and execution mode. The `_01` scaffold is marked inconclusive. Replace that assertion with an arrangement, a call to the component, and an assertion about its behavior.

The scaffold covers plugins, workflow activities, custom actions, custom APIs, and virtual table data providers. `PluginTestBase` provides in-memory helpers for seeding records, running components, and asserting against SDK values.

## Custom T4

Use `Default` to render the built-in `DataverseTest.tt`. For a named template, add an entry to `customTemplates` in `DynamicsCrm.DevKit.Cli.json` with `type` set to `DataverseTest`, a `title`, and a DevKit-compressed T4 `body`. DevKit searches for this file from the output folder upward. Visual Studio lists the titles in its **Template** dropdown. Choose one custom source per CLI command, either a named `--template` or a local `.tt` file via `--t4`. [CLI JSON configuration](DynamicsCrm.DevKit.Cli.json#dataversetest-custom-templates) · [T4 context reference](T4-Templates)

## Related pages

- [Dataverse Test Project Template](Dataverse-Test-Project-Template)
- [Item Templates](Item-Templates)

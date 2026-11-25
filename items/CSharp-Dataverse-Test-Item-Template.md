**17. C# Dataverse Test Class** adds an MSTest class to a DataverseTest project. It discovers server classes through the project's references and uses the same built-in `DataverseTest.tt` in Visual Studio and the CLI.

## Visual Studio

Select the DataverseTest project or one of its source folders. Choose **Add → New Item → 17. C# Dataverse Test Class**. In the DevKit dialog, select a **Server class**, edit the suggested **Class** name if needed, and review the preview. Choose a **Template** and select **OK** to generate the test. The dialog reads project references locally. [Dataverse Test Project Template](Dataverse-Test-Project-Template)

## CLI

The example assumes `Contoso.Server.OnUpdate` is a class in a Server project referenced by `Contoso.Tests`.

```powershell
devkit new-item --type DataverseTest --project Contoso.Tests --test-target Contoso.Server.OnUpdate
dotnet test .\Contoso.Tests\Contoso.Tests.csproj
```

Use the full class name with `--test-target`. The CLI suggests the test class name from the target. Supply `--name` to customize it or to create a scaffold when there are no discoverable targets. `--out` selects a source folder within the project. Running the command again for an existing item reports it as skipped. [new-item reference](cli-new-item)

## Generated tests

When the selected plugin follows the standard DevKit registration and guard pattern, the template creates `_00` to check stage, message, entity, and execution mode. The `_01` scaffold is marked inconclusive. Replace that assertion with an arrangement, a call to the component, and an assertion about its behavior.

The scaffold covers plugins, workflow activities, custom actions, custom APIs, and virtual table data providers. `PluginTestBase` provides in-memory helpers for seeding records, running components, and asserting against SDK values.

## Custom T4

Use `Default` to render the built-in `DataverseTest.tt`. For a named template, add an entry to `customTemplates` in `DynamicsCrm.DevKit.Cli.json` with `type` set to `DataverseTest`, a `title`, and a DevKit-compressed T4 `body`. Visual Studio lists these titles in its **Template** dropdown. The CLI accepts a title with `--template` or a local `.tt` file with `--t4`. Choose one custom source per command. [T4 context reference](T4-Templates)

## Related pages

- [Dataverse Test Project Template](Dataverse-Test-Project-Template)
- [Item Templates](Item-Templates)

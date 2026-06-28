# How To Convert Existing Plugin Registrations to DynamicsCrm.DevKit

This guide shows how to convert an existing Dataverse plugin and workflow solution so registrations are managed by `CrmPluginRegistration` attributes and deployed by DynamicsCrm.DevKit.

The sample flow is based on [TestAddCrmPluginRegistration](https://github.com/phuocle/Dynamics-Crm-DevKit/tree/master/v5/DynamicsCrm.DevKit.Tests/TestAddCrmPluginRegistration), which starts from an unmanaged solution that already contains these Dataverse components:

| Component | Type | Items |
|---|---|---|
| `AccountPlugin` | Plugin | `PostDeleteAccount`, `PreAccountMergeSynchronous`, `PreDeleteAccount` |
| `CustomWorkflow` | Workflow | `RetrieveUsers`, `SendUsersMail` |

## Prerequisites

- Visual Studio with the DynamicsCrm.DevKit extension installed.
- .NET SDK with global tool support.
- Access to the Dataverse development environment that contains the existing plugin/workflow registrations.
- A project that already compiles before conversion.

Keep the plugin and workflow assembly versions aligned with the assemblies already imported into Dataverse. If Dataverse registered `AccountPlugin` as version `1.0.0.0`, keep the converted project at `1.0.0.0`; otherwise deployment can stop with a "Plugin Assembly fully qualified name has changed" error.

## Step 1: Prepare the Working Copy

Create a working copy of the existing source, then open the solution in Visual Studio and rebuild it before changing registrations. Fix compile errors first; DevKit conversion assumes the original project is valid.

For the sample in this repository, the original working solution is in:

```text
DynamicsCrm.DevKit.Tests\TestAddCrmPluginRegistration\1.before
```

You can open the solution from that folder directly to understand the starting point. For conversion practice, copy `1.before` to `2.after` first, then do all DevKit changes in `2.after` so the original source remains unchanged.

## Step 2: Add the Shared Project

Right-click a plugin class such as `PostDeleteAccount.cs` and select **Add CrmPluginRegistration**.

If the solution does not contain the DynamicsCrm.DevKit shared project, Visual Studio shows:

![Missing Shared Project Error](images/howtos/add-crmpluginregistration/01.png)

Add a **DynamicsCrm.DevKit Shared Project** to the solution, then add a reference from the plugin project to that shared project.

If the plugin project does not reference the shared project, Visual Studio shows:

![Missing Reference Error](images/howtos/add-crmpluginregistration/02.png)

## Step 3: Install the DevKit CLI Tool

`Add CrmPluginRegistration` also needs the `devkit` command. If the CLI is not installed as a .NET global tool, Visual Studio shows:

![Install CLI Prompt](images/howtos/add-crmpluginregistration/03.png)

The install command is copied to the clipboard:

```powershell
dotnet tool install -g DynamicsCrm.DevKit.Cli
```

Verify the install:

```powershell
devkit --version
```

For a negative test of this prompt, uninstall the CLI first:

```powershell
dotnet tool uninstall -g DynamicsCrm.DevKit.Cli
```

## Step 4: Connect to Dataverse

Run **Add CrmPluginRegistration** again. If DevKit does not have an active connection, Visual Studio prompts you to sign in:

![Sign-in Prompt](images/howtos/add-crmpluginregistration/04.png)

After sign-in, DevKit queries Dataverse for plugin steps matching the selected class. When it finds existing registration data, it adds `CrmPluginRegistration` with the Dataverse step `Id` and any available image/configuration values:

![CrmPluginRegistration Added](images/howtos/add-crmpluginregistration/05.png)

## Step 5: Configure CLI Deployment

Build the solution and run `deploy.debug.bat`. If the generated DevKit CLI configuration has not been added/configured yet, deployment fails:

![Deploy Error](images/howtos/add-crmpluginregistration/06.png)

Locate the generated files in the solution folder:

- `DynamicsCrm.DevKit.Cli.json`
- `DynamicsCrm.DevKit.js`

Add them to the solution as existing items, then configure the `plugins` section in `DynamicsCrm.DevKit.Cli.json`.

![Configure Plugins Section](images/howtos/add-crmpluginregistration/07.png)

## Step 6: Handle Classes Without Existing Registration

If you run **Add CrmPluginRegistration** on a plugin class that has no Dataverse step yet, DevKit cannot read real registration data or a real step `Id`.

For example, `AccountPlugin.PostUpdateAccount` has plugin code but no registered step. DevKit asks whether it should add a placeholder attribute:

![Unregistered Step Prompt](images/howtos/add-crmpluginregistration/09.png)

If you choose **Yes**, DevKit adds:

```csharp
[CrmPluginRegistration("???", "???", StageEnum.PostOperation, ExecutionModeEnum.Synchronous, "", "AccountPlugin.PostUpdateAccount", 1, IsolationModeEnum.Sandbox, PluginType = PluginType.Plugin)]
```

Replace the placeholder values before deploying. For this sample:

```csharp
[CrmPluginRegistration("Update", "account", StageEnum.PostOperation, ExecutionModeEnum.Synchronous, "name", "AccountPlugin.PostUpdateAccount", 1, IsolationModeEnum.Sandbox, PluginType = PluginType.Plugin)]
```

If you choose **No**, DevKit does not change the class. You can still register the step manually in Dataverse first, then run **Add CrmPluginRegistration** again to read the real Dataverse registration data and `Id`.

## Step 7: Complete Plugin Conversion

Run **Add CrmPluginRegistration** for each class that already has Dataverse step data, such as:

- `AccountPlugin.PreAccountMergeSynchronous`
- `AccountPlugin.PreDeleteAccount`

Classes with **Build Action = None** do not show the **Add CrmPluginRegistration** context menu option.

Rebuild the solution and run `deploy.debug.bat`. Verify the plugin deployment result:

![Final Plugin Deployment](images/howtos/add-crmpluginregistration/10.png)

## Step 8: Convert Workflows

Open `DynamicsCrm.DevKit.Cli.json` and configure the `workflows` section for the workflow project:

![Configure Workflows Section](images/howtos/add-crmpluginregistration/11.png)

Run `deploy.debug.bat` to deploy:

![Workflow Deployment](images/howtos/add-crmpluginregistration/12.png)

## Troubleshooting

| Problem | Fix |
|---|---|
| `Please add DynamicsCrm.DevKit Shared project.` | Add the shared project to the solution. |
| `Please add reference ... Shared project to current project.` | Add a project reference from the plugin/workflow project to the shared project. |
| CLI install prompt appears | Install `DynamicsCrm.DevKit.Cli` as a .NET global tool with `dotnet tool install -g DynamicsCrm.DevKit.Cli`. |
| Placeholder `???` values were added | Replace message, table, filtering attributes, stage, mode, and step name before deploying. |
| `Plugin Assembly fully qualified name has changed` | Keep the assembly version equal to the version already registered in Dataverse, or intentionally unregister/re-register the assembly identity. |

## Related

- [VSIX Add CrmPluginRegistration command](vsix-command-add-crmpluginregistration)
- [CLI server command](cli-server)
- [Server Project Template](Server-Project-Template)
- [Shared Project Template](Shared-Project-Template)

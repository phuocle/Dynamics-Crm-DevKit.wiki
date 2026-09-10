DynamicsCrm.DevKit adds Visual Studio context menu commands for common Dataverse development tasks. These commands run inside the VSIX extension and are separate from the `devkit` CLI commands.

Most commands appear from the editor or Solution Explorer context menu. Web resource commands also appear under the `DynamicsCrm.DevKit` submenu when a deployable file is selected.

## Commands

| Command | Purpose | Visible when |
|---|---|---|
| [Deploy WebResource](vsix-command-deploy-webresource) | Deploy the selected local file to an existing Dataverse web resource and publish it. | Selected file has a web resource extension. Deployable `.ts` files show as Debug mode. |
| [Deploy New WebResource](vsix-command-deploy-new-webresource) | Create a new Dataverse web resource from the selected local file, add it to a solution, publish it, and save the mapping. | Selected file has a web resource extension. Deployable `.ts` files show as Debug mode. |
| [Deploy TypeScript Release](vsix-command-deploy-typescript-release) | Build a deployable TypeScript file in Release mode, deploy the generated JavaScript to an existing web resource, and publish it. | Selected `.ts` file is deployable and is not a generated `.form.ts` or `.webapi.ts` file. |
| [Deploy New TypeScript Release](vsix-command-deploy-new-typescript-release) | Build a deployable TypeScript file in Release mode, create a new web resource, add it to a solution, publish it, and save the mapping. | Selected `.ts` file is deployable and is not a generated `.form.ts` or `.webapi.ts` file. |
| [Upload Dynamics 365 Report](DynamicsCrm.DevKit.2019-Report-Upload-VSIX) | Upload the selected `.rdl` content to an existing Dataverse report. This command is provided by the separate `DynamicsCrm.DevKit.2019` lite VSIX. | Selected file is an `.rdl` report file. |
| [Manage Report Datasets](Manage-Report-Datasets) | Create, inspect, update, and delete FetchXML datasets in a local organization-owned Dataverse RDL. | Exactly one `.rdl` file is selected in Solution Explorer. |
| [Add CrmPluginRegistration](vsix-command-add-crmpluginregistration) | Add or update `CrmPluginRegistration` attributes on the current plugin or workflow class from Dataverse registration metadata. | Cursor is inside a non-abstract plugin or workflow class. |

## Related

* [Project Templates](Project-Templates)
* [Item Templates](Item-Templates)
* [Mapping WebResource](Mapping-WebResource)
* [New WebResource](New-WebResource)
* [Mapping Report](Mapping-Report)
* [New Report](New-Report)
* [Manage Report Datasets](Manage-Report-Datasets)


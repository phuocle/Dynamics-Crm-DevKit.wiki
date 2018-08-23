# Task
1. **Lead** can be import by Excel file and make sure the **topic always uppercase after lead imported**.
# Coding
1. Create a blank solution **```Paz.LuckeyMonkey```**
2. Add _```New Project```_ [```10. C# Shared Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Shared-Project-Template) to solution **```Paz.LuckeyMonkey```**
    * _```PL.DynamicsCrm.DevKit```_ created [```shared project```](https://www.crmanswers.net/2015/07/visual-studio-2015-crm-plugins.html) name: **```Paz.LuckeyMonkey.Shared```** with the following folders, files
        * ```Entities```
        * ```Lib```
            * ```Date.cs```
            * ```EntityBase.cs```
            * ```Extension.cs```
            * ```PluginCore.cs```
            * ```SimpleJson.cs```
2. Add _```New Project```_ [```03. C# Plugin Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Plugin-Project-Template) to solution.
    * A popup form _```Add new Plugin Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Project Name```_
    * Select **```Lead```** in the _```Project Name```_
    * Select **```9.0.2.4```** in the _```Crm Version```_ _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _```.Net version```_     
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created plugin project name: **```Paz.LuckeyMonkey.Plugin.Lead```**
3. Rebuild solution to restore _```NuGet```_ packages
4. Add _```New Item```_ [```2. C# Plugin Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Plugin-Item-Template) to **```Paz.LuckeyMonkey.Plugin.Lead```** project
    * A popup form opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * _```PL.DynamicsCrm.DevKit```_ load all messages plugin for entity **```Lead```** and bind to dropdown _```Message```_
    *  Select _```Message```_: **```Create```** - _```Stage```_: **```PreOperation```**. (It automatic selected **```Synchronous```** _```Execution```_ and not allow you change)
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created plugin class: **```PreLeadCreateSynchronous```**    
5. Open Windows Explorer, go to current solution folder, then goto **```packages\tools\PL.DynamicsCrm.DevKit.Cli.[version]```** folder. Copy file: **```PL.DynamicsCrm.DevKit.Cli.json```** to **```solution root folder```**
6. Check solution root folder and you see 2 files: **```PL.DynamicsCrm.DevKit.json```** and **```PL.DynamicsCrm.DevKit.Cli.json```**
7. Open file **```PL.DynamicsCrm.DevKit.Cli.json```** by Notepad and edit these information in section: **```plugins.profile = "DEBUG"```**
    * ```plugins.solution = "LuckeyMonkey"```
    * ```plugins.includefiles = "Paz.LuckeyMonkey.*.dll"```
7. Rebuild solution
8. Open command-line, go to **```Paz.LuckeyMonkey.Plugin.Lead```** folder, then run **```deploy.bat```** and waiting **```PL.DynamicsCrm.DevKit.Cli```** deploy to Dynamics 365
9. Open **```Plugin Registration Tool```** and verify plugin deployed
10. Open Dynamics 365 solution **```LuckeyMonkey```** and verify plugin **```Paz.LuckeyMonkey.Plugin.Lead```** added to **``` Plug-in Assemblies```** node, step **```Paz.LuckeyMonkey.Plugin.Lead.PreLeadCreateSynchronous```** added to **``` Sdk Message Processing Steps```** node
11. Add _```New Item```_ [```1. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) to **```Entities```** folder of **```Paz.LuckeyMonkey.Shared```** project.
    * A popup form opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ load all entities and bind to dropdown _```Class```_
    * Select **```Lead```** in the _```Class```_
    * Click **```OK```** and waiting, 2 files generated
      * **```Lead.cs```** you can edit/update your code here because it is a partial class.
      * **```Lead.generated.cs```** _**DON'T**_ changes this file, it will be lost when you re-generate **```Lead```** entity
12. Back to class: **```PreLeadCreateSynchronous```** and beginning code
    * Go to line 61 and code here
```csharp
//YOUR PLUGIN-CODE GO HERE
var target = (Entity)context.InputParameters["Target"];
var lead = new Shared.Entities.Lead(target);
if (lead.Subject != null)
{
    lead.Subject = lead.Subject.ToUpper();
}
```
**```Note```** You can replace **```Target```** with **```InputParameters```** that _```PL.DynamicsCrm.DevKit```_ created comment above to get an other **```InputParameters```**

15. Run **```deploy.bat```** again to deploy new code to your Dynamics 365
16. Go to Dynamics 365, create new **```Lead```** to check plugin worked or not
17. Check-in all files to your source control
18. You finished this tutorial
## Summary
This tutorial, I help you know
* Add [```10. C# Shared Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Shared-Project-Template)
* Add [```03. C# Plugin Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Plugin-Project-Template)
* Add [```1. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template)
* Add [```2. C# Plugin Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Plugin-Item-Template)
* Config **```PL.DynamicsCrm.DevKit.Cli.json```**

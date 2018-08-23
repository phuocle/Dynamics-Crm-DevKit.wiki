# Task
1. **Lead** can be import by Excel file and make sure the **topic always uppercase after lead imported**.
# Coding
1. Create a blank solution **```Paz.LuckeyMonkey```**
2. Add New Project [```10. C# Shared Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Shared-Project-Template) to solution **```Paz.LuckeyMonkey```**
    * _```PL.DynamicsCrm.DevKit```_ created [```shared project```](https://www.crmanswers.net/2015/07/visual-studio-2015-crm-plugins.html) name: **```Paz.LuckeyMonkey.Shared```** with the following folders, files
        * ```Entities```
        * ```Lib```
            * ```Date.cs```
            * ```EntityBase.cs```
            * ```Extension.cs```
            * ```PluginCore.cs```
            * ```SimpleJson.cs```
2. Add New Project [```03. C# Plugin Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Plugin-Project-Template) to solution.
    * A popup form _Add new Plugin Project_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _Project Name_
    * Select **```Lead```** in the _Project Name_
    * Select **```9.0.2.4```** in the _Crm Version_
      * _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _.Net version_     
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created plugin project name: **```Paz.LuckeyMonkey.Plugin.Lead```**
3. Rebuild solution to restore _```NuGet```_ packages
4. Add [```2. C# Plugin Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Plugin-Item-Template) to **```Paz.LuckeyMonkey.Plugin.Lead```** project
    * A popup form opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * _```PL.DynamicsCrm.DevKit```_ load all messages plugin for entity **```Lead```** and bind to dropdown Message.
    *  Select Message: **```Create```** - Stage: **```PreOperation```**. (It automatic selected **```Synchronous```** execution and not allow you change)
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created plugin class: **```PreLeadCreateSynchronous```**    
5. Open Windows Explorer, go to current solution folder, then goto **```packages\tools\PL.DynamicsCrm.DevKit.Cli.[version]```** folder. Copy file: **```PL.DynamicsCrm.DevKit.Cli.json```** to **```solution root folder```**
6. Check solution root folder and you see 2 files: **```PL.DynamicsCrm.DevKit.json```** and **```PL.DynamicsCrm.DevKit.Cli.json```**
7. Open file **```PL.DynamicsCrm.DevKit.Cli.json```** by Notepad and edit these information in section: **```plugins.profile = "DEBUG"```**
    * ```plugins.solution = "LuckeyMonkey"```
    * ```plugins.includefiles = "Paz.LuckeyMonkey.*.dll"```
7. Rebuild solution
8. Open command-line, go to **```Paz.LuckeyMonkey.Plugin.Lead```** folder, then run **```deploy.bat```** and waiting **```PL.DynamicsCrm.DevKit.Cli```** deploy to Dynamics Crm
9. Open **```Plugin Registration Tool```** and verify plugin deployed
10. Open Crm solution **```LuckeyMonkey```** and verify plugin **```Paz.LuckeyMonkey.Plugin.Lead```** added to **``` Plug-in Assemblies```** node, step **```Paz.LuckeyMonkey.Plugin.Lead.PreLeadCreateSynchronous```** added to **``` Sdk Message Processing Steps```** node
11. Add ```PL.DynamicsCrm.DevKit``` > [```21. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) to **```Entities```** folder of **```Wooow.Kool.Shared```** project.
    * A popup form opened. 
    * Select saved connection or create new connection.
      * ```PL.DynamicsCrm.DevKit``` load all entities and bind to dropdown Class.
    * Select **```Account```** in the class.
    * Click **```OK```** and waiting. 2 files generated.
      * **```Account.cs```** you can edit/update your code here because it is a partial class.
      * **```Account.generated.cs```** _**DON'T**_ changes this file, it will be lost when you re-generate **```Account```** entity.
16. Rebuild solution and get an error missing **```EntityBase```** class.
17. Add ```PL.DynamicsCrm.DevKit``` > [```22. C# EntityBase.cs```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-EntityBase-Item-Template) to **```Lib```** folder of **```Wooow.Kool.Shared```** project.
18. Rebuild solution without errors.
19. Back to class: **```PreAccountCreateSynchronous```** and beginning code
    * Go to line 30, remove comment code, edit fixed it like below
```csharp
var target = (Entity)Plugin.Context.InputParameters["Target"];
```
20. Continue write your code
```csharp
//YOUR PLUGIN-CODE GO HERE
var account = new Account(target);
if (account.Name != null)
    account.Name = account.Name.ToUpper();
```
21. run **```deploy.bat```** again to deploy new code to your Dynamics Crm.
22. Go to Dynamics Crm, create new **```Account```** to check plugin worked or not.
23. Check-in all files to your source control.
24. You finished this tutorial.

Your **```Solution Explorer```** after you finished this tutorial

![Finished Tutorial 1](https://github.com/phuocle/Dynamics-Crm-DevKit/blob/master/wiki/images/tutorials/1/finished.png)
      
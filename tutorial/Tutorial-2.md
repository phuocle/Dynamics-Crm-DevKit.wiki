# Task
* Create Unit Test Plugin
# Prerequisites
* Finish [Tutorial 1](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
# Coding
1. Add _```New Project```_  [```09. C# ProxyTypes Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/ProxyTypes-Project-Template) to your solution
    * A popup form _```Add new Proxy Types Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected, click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created project name: **```Paz.LuckeyMonkey.ProxyTypes```**
2. Rebuild solution to restore **```NuGet```** packages
3. **```Execute File```** **```run.bat```** of **```Paz.LuckeyMonkey.ProxyTypes```** project, waiting **```CrmSvcUtil```** generate code to **```GeneratedCode.cs```** file.
4. Rebuild solution without errors
5. Add _```New Project```_ [```06. C# Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Test-Project-Template) to your solution
    * A popup form _```Add new Test Project```_ opened
    * Dropdown list all available projects test
    * Select **```Paz.LuckeyMonkey.Plugin.Lead```**
    * Select **```9.0.2.4```** in the _```Crm Version```_ _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _```.Net version```_ 
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created test project name: **```Paz.LuckeyMonkey.Plugin.Lead.Test```**
6. Rebuild solution to restore **```NuGet```** packages
7. Add _```New Item```_ [```05. C# Test Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Item-Template) to **```Paz.LuckeyMonkey.Plugin.Lead.Test```** project
    * A popup form _```Add new Test CLass```_ opened
    * Dropdown list all available test class
    * Select **```PreLeadCreateSynchronous```**
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created test class: **```PreLeadCreateSynchronousTest```**
7. Rebuild solution without errors
8. Open **```Test Explorer```** window and **```Run All```** tests.
    * 4 passed tests.
    * 1 failed test.
9. Edit failed test
```csharp
[TestMethod]
public void PreLeadCreate_LeadSubjectAlwaysUppercase()
{
    //setup
    Context.ProxyTypesAssembly = Assembly.GetAssembly(typeof(ProxyTypesAssembly));
    Context.Data.Clear();
    var subject = "lowcase subject";
    var target = new Entity("lead")
    {
        ["leadid"] = Guid.NewGuid(),
        ["subject"] = subject
    };
    PluginContext.InputParameters["Target"] = target;

    //run
    Context.ExecutePluginWithConfigurations<PreLeadCreateSynchronous>(PluginContext, null, null);

    //result
    var resultTarget = (Entity)PluginContext.InputParameters["Target"];
    var lead = new Shared.Entities.Lead(resultTarget);
    Assert.AreEqual(subject.ToUpper(), lead.Subject, false);
}
```
10. **```Run All```** tests again
    * 5 passed tests
11. Check-in all files to your source control
12. You finished this tutorial
## Summary
This tutorial, you know howto
* Add [```09. C# ProxyTypes Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/ProxyTypes-Project-Template)
* Add [```06. C# Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Test-Project-Template)
* Add [```05. C# Test Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Item-Template)
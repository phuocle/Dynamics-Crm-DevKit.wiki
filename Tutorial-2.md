# Task
Create Unit Test project for plugin: **```Paz.LuckeyMonkey.Plugin.Lead```**
# Coding
1. Add _```New Project```_  [```9. C# ProxyTypes Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/ProxyTypes-Project-Template) to your solution
    * A popup form _```Add new Proxy Types Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected, click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created project name: **```Paz.LuckeyMonkey.ProxyTypes```**
2. Rebuild solution to restore **```NuGet```** packages
3. **```Execute File```** **```run.bat```** of **```Paz.LuckeyMonkey.ProxyTypes```** project, waiting **```CrmSvcUtil```** generate code to **```GeneratedCode.cs```** file.
4. Rebuild solution without errors
5. Add _```New Project```_ [```6. C# Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Test-Project-Template) to your solution
    * A popup form _```Add new Test Project```_ opened
    * Dropdown list all available projects test
    * Select **```Paz.LuckeyMonkey.Plugin.Lead```**
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created test project name: **```Paz.LuckeyMonkey.Plugin.Lead.Test```**
6. Rebuild solution to restore **```NuGet```** packages
7. Add _```New Item```_ [```5. C# Test Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Item-Template) to **```Paz.LuckeyMonkey.Plugin.Lead.Test```** project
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
public void PreAccountCreate_Test_AccountName_Is_Null()
{
    //setup
    Context.ProxyTypesAssembly = Assembly.GetAssembly(typeof(ProxyTypesAssembly));
    Context.Data.Clear();
    var target = new Shared.Entities.Account
    {
        AccountId = Guid.NewGuid()
    };
    PluginContext.InputParameters["Target"] = target.GetCreateEntity();

    //run
    var plugin = Context.ExecutePluginWith<PreAccountCreateSynchronous>(PluginContext);

    //result
    var resultTarget = (Entity)PluginContext.InputParameters["Target"];
    var account = new Shared.Entities.Account(resultTarget);
    Assert.IsNull(account.Name);
}

[TestMethod]
public void PreAccountCreate_Test_AccountName_UpperCase()
{
    //setup
    Context.ProxyTypesAssembly = Assembly.GetAssembly(typeof(ProxyTypesAssembly));
    Context.Data.Clear();
    var target = new Shared.Entities.Account
    {
        AccountId = Guid.NewGuid(),
        Name = "Hello World"
    };
    PluginContext.InputParameters["Target"] = target.GetCreateEntity();

    //run
    var plugin = Context.ExecutePluginWith<PreAccountCreateSynchronous>(PluginContext);

    //result
    var resultTarget = (Entity)PluginContext.InputParameters["Target"];
    var account = new Shared.Entities.Account(resultTarget);
    Assert.AreEqual(account.Name, "HELLO WORLD");
}
```
10. **```Run All```** tests again.
    * 6 passed tests.
11. Check-in all files to your source control.
12. You finished this tutorial.

Your **```Solution Explorer```** after you finished this tutorial

![Finished Tutorial 2](https://github.com/phuocle/Dynamics-Crm-DevKit/blob/master/wiki/images/tutorials/2/finished.png)
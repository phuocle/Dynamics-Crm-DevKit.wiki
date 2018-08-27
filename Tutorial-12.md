# Task
* Create UI Automation Test
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
* Finish [Tutorial 5: Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5)
* Finish [Tutorial 6: WebApiClient](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6)
* Finish [Tutorial 7: Custom Action](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7)
* Finish [Tutorial 8: Plugin and Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-8)
* Finish [Tutorial 9: Qualify Lead](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-9)
* Finish [Tutorial 10: Unit Test Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-10)
# Coding
1. Add _```New Project```_ [```08. C# Ui Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Ui-Test-Project-Template) to your solution
    * A popup form _```Add new Test Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Project Name```_
    * Keep the text box _```Project Name```_ empty
    * Select **```9.0.2.4```** in the _```Crm Version```_ _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _```.Net version```_ 
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created test project name: **```Paz.LuckeyMonkey.UiTest```**
2. Rebuild solution to restore **```NuGet```** packages
3. Add _```New Item```_ [```06. C# Test Ui Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Ui-Item-Template) to **```Paz.LuckeyMonkey.UiTest```** project
    * A popup form _```Add new Ui Test CLass```_ opened
    * Enter **```QualifyLead```** in the _```Class Name```_
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created test class: **```QualifyLeadTest```**
4. Open file **```App.config```** and update key **```OnlineCrmUrl```** to your current crm
5. 
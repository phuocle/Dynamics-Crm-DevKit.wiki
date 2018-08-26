# Task
* Create Javascript Unit Test for project **```Paz.LuckeyMonkey.WebResource```**
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
# Coding
1. Add _```New Item```_ [```09. JavaScript Test```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Test-Item-Template) to **```test```** folder of **```Paz.LuckeyMonkey.WebResource```** project
    * A popup form _```Add new Js Test Class```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Entity```_
    * Select **```Lead```** in the _```Entity```_
    * Click **```OK```**
2. _```PL.DynamicsCrm.DevKit```_ created **```Lead.test.js```** file under folder **```test```**
3. Rebuild solution to restore **```NuGet```** packages
4. Make sure you have **```node_modules```** in the project **```Paz.LuckeyMonkey.WebResource```**, if **```NOT```** you should run **```npm install```** in the **```Command Windows Promt```** of the project folder **```Paz.LuckeyMonkey.WebResource```**
5. 
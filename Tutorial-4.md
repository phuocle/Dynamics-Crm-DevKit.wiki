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
5. Back to the **```Lead.js```** file and edit the return value of variable **```formLead```** like bellow
```javascript
	return {
		OnLoad: onLoad,
		OnSave: onSave,
		__SubjectAddOnChange__: SubjectAddOnChange,
		__PhoneAddOnChange__: PhoneAddOnChange
	};
```
6. Edit the **```Lead.test.js```**
```javascript
///<reference path="../entities/Lead.intellisense.js" />
///<reference path="mock.intellisense.js" />
define(['xrm-mock', 'sinon'], function (xrm_mock, sinon) {
    var mock = new DevKitXrmMock(xrm_mock, "lead");
    var server = new DevKitServerMock(sinon);
    describe('Lead.js Test', function () {
        it("OnLoad - FormCreate", function () {
            //setup
            mock.FormType = OptionSet.FormType.Create;
            mock.Field("subject", "hello");
            mock.Field("telephone1", "123");
            mock.Field("mobilephone", "456");

            //execute
            formLead.OnLoad();
            formLead.__SubjectAddOnChange__();
            formLead.__PhoneAddOnChange__();

            //result
            var form = new LuckeyMonkey.FormLead();
            expect(form.Body.Subject.Disabled).toBe(false);
            expect(form.Body.Subject.Value).toBe("HELLO");
            expect(form.Body.Telephone1.RequiredLevel).toBe(OptionSet.FieldRequiredLevel.Required);
            expect(form.Body.MobilePhone.RequiredLevel).toBe(OptionSet.FieldRequiredLevel.Required);

            //setup again
            form.Body.Telephone1.Value = null;
            form.Body.MobilePhone.Value = null;
            //run again
            formLead.__PhoneAddOnChange__();
            //result again
            expect(form.Body.Telephone1.RequiredLevel).toBe(OptionSet.FieldRequiredLevel.None);
            expect(form.Body.MobilePhone.RequiredLevel).toBe(OptionSet.FieldRequiredLevel.None);
        });
        it("OnLoad - FormEdit", function () {
            //setup
            mock.Field("subject", "hello");
            mock.FormType = OptionSet.FormType.Update;

            //execute
            formLead.OnLoad();

            //result
            var form = new LuckeyMonkey.FormLead();
            expect(form.Body.Subject.Disabled).toBe(true);
        });        
    });
});
```
7. Please **```DON'T```** copy/paste code. Try **```typing```** to get **```intellisense```** that _```PL.DynamicsCrm.DevKit```_ support
8. Right-click on code window **```Lead.test.js```** and select **```Run JS Tests```** menu of the **```Chutzpah Extensions```** and you get the result below
```text
------ Test started: File: C:\src\github\Dynamics-Crm-DevKit\tutorials\Paz.LuckeyMonkey.WebResource\test\Lead.test.js ------
2 passed, 0 failed, 2 total (chutzpah).

========== Total Tests: 2 passed, 0 failed, 2 total ==========
```
9. You can run view the **```code coverage```** by select menu **```Run Chutzpah With```** > **```Coverage```**
10. Check-in all files to your source control
11. You finished this tutorial
## Summary
This tutorial, you know howto
* Add [```09. JavaScript Test```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Test-Item-Template)
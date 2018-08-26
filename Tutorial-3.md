# Task
* When creating lead, topic field always uppercase. But when editing, it cannot edit
* When creating/editing lead, if user enter Business Phone they should be enter Mobile Phone too and vice versa. Otherwise, 2 fields can be blank
# Prerequisites
* Finish [Tutorial 1](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
# Coding
1. Add _```New Project```_ [```05. C# WebResource Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/WebResource-Project-Template) to your solution
    * A popup form _```Add new WebResource Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected, click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created project name: **```Paz.LuckeyMonkey.WebResource```**
2. Rebuild solution to restore **```NuGet```** packages
3. Open file **```PL.DynamicsCrm.DevKit.Cli.json```** by Notepad and edit these information in section: **```webresources.profile = "DEBUG"```**
    * ```webresources.solution = "LuckeyMonkey"```
    * ```webresources.prefix = "paz_"```
4. Open file **```PL.DynamicsCrm.DevKit.json```** by Notepad and edit
    * ```SolutionPrefix = "paz_"```
5. Add _```New Item```_ [```07. JavaScript Form```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Form-Item-Template) to **```entities```** folder of **```Paz.LuckeyMonkey.WebResource```** project
    * A popup form _```Add new Js Form Class```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Entity```_
    * Select **```Lead```** in the _```Entity```_ then click **```Load Forms```** button
    * Select **```Lead```** in the list checkbox (This list load all forms **```Lead```**)
    * Click **```OK```**
6. _```PL.DynamicsCrm.DevKit```_ created **```3```** JavaScript files
      * **```Lead.js```** write your JavaScript code here, **```deploy```** this file to Dynamics 365
      * **```Lead.form.js```** _**```DON'T```**_ changes this file, it will be lost when you re-generate, **```deploy```** this file to Dynamics 365
      * **```Lead.intellisense.js```** _**```DON'T```**_ changes this file, it will be lost when you re-generate. _**```DON'T```**_ **```deploy```** this file to Dynamics 365
7. If you are using **```Visual Studio 2017```** please **```turn off```** **```Enable the new JavaScript language service```** in the **```Tools```** -> **```Options```** -> **```Text Editor```** -> **```JavaScript/TypeScript```** -> **```Language Service```** and restart **```Visual Studio```**
8. Open **```Lead.js```** and begin coding. Please **```DON'T```** copy/paste code. Try **```typing```** to get **```intellisense```** that _```PL.DynamicsCrm.DevKit```_ support
```javascript
///<reference path='Lead.intellisense.js' />
var formLead = (function () {
	function onLoad(executionContext) {
	    var form = new LuckeyMonkey.FormLead(executionContext);	    
	    if (form.FormType !== OptionSet.FormType.Create) {
	        form.Body.Subject.Disabled = true;
	    }
	    else {
	        form.Body.Subject.AddOnChange(SubjectAddOnChange);
	    }
	    form.Body.Telephone1.AddOnChange(PhoneAddOnChange);
	    form.Body.MobilePhone.AddOnChange(PhoneAddOnChange);
	}
	function onSave(executionContext) {
	
	}
	function SubjectAddOnChange(executionContext) {
	    var form = new LuckeyMonkey.FormLead(executionContext);
	    if (form.Body.Subject.Value !== null) {
	        form.Body.Subject.Value = form.Body.Subject.Value.toUpperCase();
	    }
	}
	function PhoneAddOnChange(executionContext) {
	    var form = new LuckeyMonkey.FormLead(executionContext);
	    if (form.Body.Telephone1.Value !== null ||
                form.Body.MobilePhone.Value !== null) {
	        form.Body.Telephone1.RequiredLevel = OptionSet.FieldRequiredLevel.Required;
	        form.Body.MobilePhone.RequiredLevel = OptionSet.FieldRequiredLevel.Required;
	    }
	    else {
	        form.Body.Telephone1.RequiredLevel = OptionSet.FieldRequiredLevel.None;
	        form.Body.MobilePhone.RequiredLevel = OptionSet.FieldRequiredLevel.None;
	    }
	}
	return {
		OnLoad: onLoad,
		OnSave: onSave
	};
})();
```
9. Open **```Lead Form```** design. Click **```Form Properties```** 
    * Add library: **```paz_/entities/Lead.form.js```** to section: **```Form Libraries```**
    * Add library: **```paz_/entities/Lead.js```** to section: **```Form Libraries```**
    * Add function **```formLead.OnLoad```** of library **```paz_/entities/Lead.js```** to section **```Event Handlers```**. Make sure you checked **```Pass execution context as first parameter```**
10. **```Save```** then **```Publish```** form
11. Go to Dynamics 365, create/edit **```Lead```** and check your task
12. Check-in all files to your source control
13. You finished this tutorial
## Summary
This tutorial, you know howto
* Add [```05. C# WebResource Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/WebResource-Project-Template)
* Add [```07. JavaScript Form```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Form-Item-Template)
* Config _```PL.DynamicsCrm.DevKit.Cli.json```_ for **```WebResource```**
* Config _```PL.DynamicsCrm.DevKit.json```_ for **```deploy```** **```javascript```** from **```Visual Studio```**
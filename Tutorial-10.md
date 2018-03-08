# Task
* In the **```Account```** form, if **```Industry```** field is [**```Accounting```** or **```Consumer Services```**] selected, field **```SIC Code required```**. Otherwise, **```none```**.
# Coding
1. Open **```Account.js```** in **```Wooow.Kool.WebResource```** project and edit these code
```javascript
function onLoad(executionContext) {
    ImportJsFiles(["WebApiClient", "entities/Account.form", "entities/Account.webapi"], function (WebApiClient) {
        var account = new Kool.Form.Account(executionContext);
        if (account.FormType == OptionSet.FormType.Create) {
            account.Body.Name.Disabled = false;
        }
        else if (account.FormType == OptionSet.FormType.BulkEdit ||
            account.FormType == OptionSet.FormType.Update) {
            account.Body.Name.Disabled = true;
        }
        account.Body.IndustryCode.AddOnChange(function () {
            if(account.Body.IndustryCode.Value == OptionSet.IndustryCode.Accounting ||
                account.Body.IndustryCode.Value == OptionSet.IndustryCode.Consumer_Services) {
                account.Body.SIC.RequiredLevel = OptionSet.FieldRequiredLevel.Required;
            }
            else {
                account.Body.SIC.RequiredLevel = OptionSet.FieldRequiredLevel.None;
            }
        });
    });
}
```
_**DON'T**_ copy/paste code. Typing to get your intellisense experience.

![Intellisense](https://github.com/phuocle/Dynamics-Crm-DevKit/blob/master/wiki/images/tutorials/10/intellisense.gif)

2. Right click on **```Visual Studio```** and select **```PL.DynamicsCrm.DevKit - Publish WebResource```**
   * You received error.
   * Open file **```PL.DynamicsCrm.DevKit.json```** in the root folder of solution **```Wooow.Kool```*** and edit ```"SolutionPrefix":null,``` to ```"SolutionPrefix":"wo_",```
   * Right click deploy again
3. Go to Crm, press **```Ctrl+F5```** force reload browser.
4. Your result 

![Result](https://github.com/phuocle/Dynamics-Crm-DevKit/blob/master/wiki/images/tutorials/10/result.gif)

Your **```Solution Explorer```** not change.

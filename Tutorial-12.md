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
* Finish [Tutorial 11: Unit Test Custom Action](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-11)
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
5. Edit **```QualifyLeadTest.cs```**
```CSharp
    [TestClass]
    public class QualifyLeadTest
    {
        private readonly SecureString _username = System.Configuration.ConfigurationManager.AppSettings["Username"].ToSecureString();
        private readonly SecureString _password = System.Configuration.ConfigurationManager.AppSettings["Password"].ToSecureString();
        private readonly Uri _xrmUri = new Uri(System.Configuration.ConfigurationManager.AppSettings["OnlineCrmUrl"].ToString());

        [TestMethod]
        public void UiQualifyLeadTest()
        {
            using (var chrome = new Browser(TestSettings.Options))
            {
                var key = $"key{new Random().Next().ToString("000000")}";
                chrome.LoginPage.Login(_xrmUri, _username, _password);                
                chrome.Navigation.OpenSubArea("Sales", "Leads");
                chrome.Grid.SwitchView("All Leads");
                chrome.CommandBar.ClickCommand("New");
                chrome.Entity.SetValue("subject", key);
                var fields = new List<Field>
                {
                    new Field() {Id = "firstname", Value = key},
                    new Field() {Id = "lastname", Value = key}
                };
                chrome.Entity.SetValue(new CompositeControl() { Id = "fullname", Fields = fields });
                chrome.Entity.SetValue("paz_field1", key);                
                chrome.Entity.SetValue("companyname", key);
                chrome.CommandBar.ClickCommand("Save & Close");
                chrome.Grid.SwitchView("Open Leads");
                chrome.Grid.SelectRecord(0);
                chrome.CommandBar.ClickCommand("Edit");
                chrome.ThinkTime(1000);
                chrome.CommandBar.ClickCommand("Qualify");
                chrome.ThinkTime(10000);
                //now check real data ??
                //check Account
                var fetchData = new
                {
                    name = key
                };
                var fetchXml = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='account'>
    <attribute name='accountid'/>
    <filter type='and'>
      <condition attribute='name' operator='eq' value='{fetchData.name}'/>
    </filter>
  </entity>
</fetch>
";
                var accounts = AppSettings.CrmService.RetrieveAll<Account>(fetchXml);
                Assert.AreEqual(1, accounts.Count);
                var account = accounts[0];
                var accountId = account.Id;
                //check lead
                var fetchData2 = new
                {
                    subject = key
                };
                var fetchXml2 = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='lead'>
    <attribute name='leadid'/>
    <attribute name='subject'/>
    <attribute name='statecode'/>
    <filter type='and'>
      <condition attribute='subject' operator='eq' value='{fetchData2.subject}'/>
    </filter>
  </entity>
</fetch>
";
                var leads = AppSettings.CrmService.RetrieveAll<Lead>(fetchXml2);
                Assert.AreEqual(1, leads.Count);
                var lead = leads[0];
                Assert.AreEqual(key.ToUpper(), lead.Subject, false);
                Assert.AreEqual(Shared.Entities.LeadOptionSets.StateCode.Qualified, lead.StateCode.Value);
                var leadId = lead.Id;
                //check contact
                var fetchData3 = new
                {
                    firstname = key,
                    lastname = key
                };
                var fetchXml3 = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='contact'>
    <attribute name='contactid'/>
    <filter type='and'>
      <condition attribute='firstname' operator='eq' value='{fetchData3.firstname}'/>
      <condition attribute='lastname' operator='eq' value='{fetchData3.lastname}'/>
    </filter>
  </entity>
</fetch>
";
                var contacts = AppSettings.CrmService.RetrieveAll<Contact>(fetchXml3);
                Assert.AreEqual(1, contacts.Count);
                var contact = contacts[0];
                var contactId = contact.Id;
                //check email
                var fetchData4 = new
                {
                    regardingobjectid = leadId
                };
                var fetchXml4 = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='email'>
    <attribute name='activityid'/>
    <filter type='and'>
      <condition attribute='regardingobjectid' operator='eq' value='{fetchData4.regardingobjectid}'/>
    </filter>
  </entity>
</fetch>
";
                var emails = AppSettings.CrmService.RetrieveAll<Email>(fetchXml4);
                Assert.AreEqual(2, emails.Count);
                //Delete data
                AppSettings.CrmService.Delete(Email.EntityLogicalName, emails[1].Id);
                AppSettings.CrmService.Delete(Email.EntityLogicalName, emails[0].Id);
                AppSettings.CrmService.Delete(Contact.EntityLogicalName, contactId);
                AppSettings.CrmService.Delete(Account.EntityLogicalName, accountId);
                AppSettings.CrmService.Delete(Lead.EntityLogicalName, leadId);
                //Success delete data
                Assert.IsTrue(true);
            }
        }
    }
```
**```NOTED```** You should add [```01. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) class: **```Contact```** to **```Entities```** folder of **```Paz.LuckeyMonkey.Shared```** project

6. Run **```Unit Test```** and **```passed```**
7. Check-in all files to your source control
8. You finished this tutorial
## Summary
This tutorial, you know howto
* Add [```08. C# Ui Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Ui-Test-Project-Template)
* Add [```06. C# Test Ui Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Ui-Item-Template)
* Edit **```App.config```**
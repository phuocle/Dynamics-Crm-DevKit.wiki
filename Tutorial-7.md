# Task
* Qualify lead don't create Opportunity, create Account and move to Account page after success qualified
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
* Finish [Tutorial 5: Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5)
* Finish [Tutorial 6: WebApiClient](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6)
# Coding
1. Goto Dynamics 365, create a **```Custom Action```** then **```Activated```** with these information bellow
* _```Process Name```_: **```Ajax```**
* _```Unique Name```_: **```paz_Ajaz```**
* _```Entity```_: **```None (global)```**
* _```Arguments```_
    * _```Name```_: **```function```**, _```Type```_: **```String```**, _```Required```_: **```Required```**, _```Direction```_: **```Input```**
    * _```Name```_: **```jsonInput```**, _```Type```_: **```String```**, _```Required```_: **```Optional```**, _```Direction```_: **```Input```**
    * _```Name```_: **```jsonOutput```**, _```Type```_: **```String```**, _```Required```_: **```Required```**, _```Direction```_: **```Output```**
2. Add _```New Project```_ [```02. C# Custom Action Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Custom-Action-Project-Template) to solution.
    * A popup form _```Add new Custom Action Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * Keep the text box _```Project Name```_ empty
    * Select **```9.0.2.4```** in the _```Crm Version```_ _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _```.Net version```_     
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created workflow project name: **```Paz.LuckeyMonkey.CustomAction```**
3. Rebuild solution to restore _```NuGet```_ packages
4. Add _```New Item```_ [```04. C# Custom Action Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Custom-Action-Item-Template) to **```Paz.LuckeyMonkey.CustomAction```** project
    * A popup form opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Message```_
    * Select **```paz_Ajax```**
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created custom action class: **```PostNonepaz_AjaxSynchronous```**
5. Edit **```ExecuteCustomAction```** like bellow
```CSharp
        private ParameterCollection ExecuteCustomAction(IPluginExecutionContext context, IOrganizationServiceFactory serviceFactory, IOrganizationService service, ITracingService tracing)
        {
            var outputs = new ParameterCollection();
            //YOUR CUSTOM ACTION BEGIN HERE
            var function = (string)context.InputParameters["function"];
            var jsonInput = (string)context.InputParameters["jsonInput"];
            var @return = string.Empty;
            switch (function)
            {
                case "QualifyLead":
                    var qualifyLead = new QualifyLead();
                    @return = qualifyLead.Do(context, service, tracing, jsonInput);
                    break;
            }
            outputs.Add(new KeyValuePair<string, object>("jsonOutput", @return));
            return outputs;
        }
```
6. Class **```QualifyLead```**
```CSharp
    public class QualifyLead
    {
        private class InputQualifyLead
        {
            public string LeadId { get; set; }
        }

        private class OutputQualifyLead
        {
            public string AccountId { get; set; }
            public bool Status { get; set; }
        }

        internal string Do(IPluginExecutionContext context, IOrganizationService service, ITracingService tracing, string jsonInput)
        {
            //Parse jsonInputto strong type InputQualifyLead
            var input = SimpleJson.DeserializeObject<InputQualifyLead>(jsonInput);
            //Call request QualifyLead
            var request = new QualifyLeadRequest()
            {
                CreateAccount = true,
                CreateOpportunity = false,
                CreateContact = true,
                LeadId = new EntityReference(Lead.EntityLogicalName, Guid.Parse(input.LeadId)),
                Status = new OptionSetValue((int)StatusCode.Qualified)
            };
            var response = (QualifyLeadResponse)service.Execute(request);
            var account = response.CreatedEntities.FirstOrDefault(r => r.LogicalName == Account.EntityLogicalName);
            //Prepare output and Serialize to jsonOutput
            var output = new OutputQualifyLead
            {
                Status = account != null,
                AccountId = account?.Id.ToString()
            };
            return SimpleJson.SerializeObject(output);
        }
    }
```
**```NOTED```** You should add [```01. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) class: **```Account```** to **```Entities```** folder of **```Paz.LuckeyMonkey.Shared```** project

7. Run **```deploy.bat```** of project **```Paz.LuckeyMonkey.CustomAction```**
8. Check-in all files to your source control
9. You finished this tutorial
## Summary
This tutorial, you know howto
* Add [```02. C# Custom Action Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Custom-Action-Project-Template)
* Add [```04. C# Custom Action Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Custom-Action-Item-Template)
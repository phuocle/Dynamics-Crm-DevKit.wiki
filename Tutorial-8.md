# Task
* Lead have 3 custom fields: LEAD_FIELD1, LEAD_FIELD2, LEAD_FIELD3 mapping correspond with 3 custom fields: ACC_FIELD1, ACC_FIELD2, ACC_FIELD3 in Account. When lead qualified, make sure 3 custom fields should copy from lead to account
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
* Finish [Tutorial 5: Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5)
* Finish [Tutorial 6: WebApiClient](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6)
* Finish [Tutorial 7: Custom Action](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7)
# Coding
1. Goto Dynamics 365 and do the following configure
* **```Lead```** entity, add **```3```** _```Single Line of Text```_ fields: **```paz_field1```**, **```paz_field2```**, **```paz_field3```**
* **```Account```** entity, add **```3```** _```Single Line of Text```_ fields: **```paz_field1```**, **```paz_field2```**, **```paz_field3```**
2. Create plugin project **```Paz.LuckeyMonkey.Plugin.Account```**
3. Create plugin class **```PreAccountCreateSynchronous```**
4. The **```ExecutePlugin```** function like bellow
```CSharp
        private void ExecutePlugin(IPluginExecutionContext context, IOrganizationServiceFactory serviceFactory, IOrganizationService service, ITracingService tracing)
        {
            //var target = (???)context.InputParameters["Target"];
            //var preEntity = (Entity)context.PreEntityImages["PreImage"];
            //var postEntity = (Entity)context.PreEntityImages["PostImage"];
            //YOUR PLUGIN-CODE GO HERE
            WhenALeadQualify(context, serviceFactory, service, tracing);
        }

        private void WhenALeadQualify(IPluginExecutionContext context, IOrganizationServiceFactory serviceFactory, IOrganizationService service, ITracingService tracing)
        {
            var target = (Entity)context.InputParameters["Target"];
            var account = new Shared.Entities.Account(target);//Bind account entity to Account Strong Type Late Bound by PL.DynamicsCrm.DevKit
            if (account.OriginatingLeadId != null) //check this field to make sure Account created by Qualify Lead
            {
                //Reading mapping Lead fields
                var fetchData = new
                {
                    leadid = account.OriginatingLeadId.Id
                };
                var fetchXml = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='lead'>
    <attribute name='leadid'/>
    <attribute name='paz_field3'/>
    <attribute name='paz_field2'/>
    <attribute name='paz_field1'/>
    <order attribute='paz_field3' descending='false'/>
    <filter type='and'>
      <condition attribute='leadid' operator='eq' value='{fetchData.leadid}'/>
    </filter>
  </entity>
</fetch>
";
                var rows = service.RetrieveMultiple(new FetchExpression(fetchXml));
                if (rows.Entities.Count == 0) return;//Lead not found
                var lead = new Shared.Entities.Lead(rows.Entities[0]);//Bind lead entity to Lead Strong Type Late Bound by PL.DynamicsCrm.DevKit
                account.paz_Field1 = lead.paz_Field1;
                account.paz_Field2 = lead.paz_Field2;
                account.paz_Field3 = lead.paz_Field3;
            }
        }
```
**```NOTED```**
* You should **```re-add again```** [```01. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) class: **```Account```**, **```Lead```** to **```Entities```** folder of **```Paz.LuckeyMonkey.Shared```** project
* **```re-add again```** mean you **```add```** [```01. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) class, but the process only generate a **```*.generated.cs```**
5. Create unit test plugin project **```Paz.LuckeyMonkey.Plugin.Account.Test```**
6. Create unit test plugin class **```PreAccountCreateSynchronousTest```**
7. Edit unit test like bellow
```CSharp
        public void PreAccountCreate_Test_WhenALeadQualify()
        {
            //prepare data
            //1. Lead
            var LEAD_ID = Guid.Parse("{00000000-0000-0000-0000-000000000001}");
            var lead = new Entity("lead");
            lead["leadid"] = LEAD_ID;
            lead["paz_field1"] = "abc";
            lead["paz_field2"] = null;
            lead["paz_field3"] = "def";

            //2. target
            var target = new Entity("account");
            target["originatingleadid"] = new EntityReference("lead", LEAD_ID);

            //setup
            Context.ProxyTypesAssembly = Assembly.GetAssembly(typeof(ProxyTypesAssembly));
            Context.Data.Clear();
            Context.Data.Add("lead", new Dictionary<Guid, Entity> {
                { LEAD_ID, lead }
            });
            PluginContext.InputParameters["Target"] = target;
            //run
            Context.ExecutePluginWithConfigurations<PreAccountCreateSynchronous>(PluginContext, null, null);
            //result
            var result = PluginContext.InputParameters["Target"] as Entity;
            var account = new Shared.Entities.Account(result);
            Assert.AreEqual(account.paz_Field1, "abc");
            Assert.AreEqual(account.paz_Field2, null);
            Assert.AreEqual(account.paz_Field3, "def");
        }
```
8. Run this unit test and you received an error because the **```ProxyTypes```** **```DON'T```** know any fields you just **```created```**
7. Run **```run.bat```** in the project **```Paz.LuckeyMonkey.ProxyTypes```** to **```re-generated```** file **```GeneratedCode.cs```**

**```NOTED```** when you **```changed```** metadata, you should **```re-generated```** the **```ProxyTypes```**

9. Run this unit test again and you **```passed```**
10. Check-in all files to your source control
11. You finished this tutorial
## Summary
This tutorial, you know howto
* **```re-generated```** the **```ProxyTypes```** when a new **```metadata added/edit```**
**Dynamics Crm DevKit** contains:

* [[19 projects/items template.|Projects and Items Template]]
* [[Integrated with Visual Studio|Integrated with Visual Studio]] that easy deploy WebResource.
* [[CLI program|CLI]] easy deploy plugins, workflows, custom actions, webresources.

#  Scenario
A service provider **Paz** implement a project **LuckeyMonkey** with these requirements
1. Lead can be import by Excel file and make sure the topic always uppercase after lead imported ([Tutorial 1](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1))
2. When creating lead, topic field always uppercase. But when editing, it cannot edit ([Tutorial 3](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3))
3. When creating/editing lead, if user enter Business Phone they should be enter Mobile Phone too and vice versa. Otherwise, 2 fields can be blank ([Tutorial 3](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3))
4. When lead created, send an email (with an email template) notification to all team members of the current user belong to teams ([Tutorial 5](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5))
5. Lead can qualify by a user who has security role: "Qualify Lead" ([Tutorial 6](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6))
6. Qualify lead don't create Opportunity, create Account and move to Account page after success qualified ([Tutorial 7](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7))
7. Lead have 3 custom fields: LEAD_FIELD1, LEAD_FIELD2, LEAD_FIELD3 mapping correspond with 3 custom fields: ACC_FIELD1, ACC_FIELD2, ACC_FIELD3 in Account. When lead qualified, make sure 3 custom fields should copy from lead to account ([Tutorial 8](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-8))
8. When a lead qualified, send an email (with an email template) notification to all team members of the current user belong to teams ([Tutorial 9](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-9))

# And
1. Unit test for Javascript code ([Tutorial 4](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4))
2. Unit test for C# code  ([Tutorial 2](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)), ([Tutorial 10](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-10)), ([Tutorial 11](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-11))
4. UI automation test ([Tutorial 12](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-12))
5. DevOps for CI/CD

# Setup environments
### Dynamics 365
* A default Dynamics 365 Trial instance
* Publisher: **PAZ** - prefix: **paz_** - Option Value Prefix: **50,000**
* Solution Name: **LuckeyMonkey** (reference to **PAZ** publisher)
* Download managed solution: [ViewFetchXML_1_2_managed.zip](https://github.com/phuocle/View-FetchXML/blob/master/Solutions/ViewFetchXML_1_2_managed.zip) and install to your Dynamics 365 Trial
### Visual Studio
* Download and install Visual Studio extensions: [Chutzpah Test Runner Context Menu Extension](https://marketplace.visualstudio.com/items?itemName=vs-publisher-2795.ChutzpahTestRunnerContextMenuExtension)
* Download and install Visual Studio extensions: [Chutzpah Test Adapter for the Test Explorer](https://marketplace.visualstudio.com/items?itemName=vs-publisher-2795.ChutzpahTestAdapterfortheTestExplorer)
* Create a blank solution **Paz.LuckeyMonkey.sln**
### Windows tools
* Download and install [XrmToolBox](https://www.xrmtoolbox.com/)
* Download and install [NodeJs](https://nodejs.org/en/download/)
* Download and install Chrome Extensions [Dynamics CRM Power Pane](https://chrome.google.com/webstore/detail/dynamics-crm-power-pane/eadknamngiibbmjdfokmppfooolhdidc)
# Tutorials
* [[Tutorial 1: Plugin|Tutorial-1]]
* [[Tutorial 2: Unit Test Plugin|Tutorial-2]]
* [[Tutorial 3: WebResource|Tutorial-3]]
* [[Tutorial 4: Unit Test WebResource|Tutorial-4]]
* [[Tutorial 5: Custom Workflow|Tutorial-5]]
* [[Tutorial 6: WebApiClient|Tutorial-6]]
* [[Tutorial 7: Custom Action|Tutorial-7]]
* [[Tutorial 8: Plugin and Unit Test Plugin|Tutorial-8]]
* [[Tutorial 9: Qualify Lead|Tutorial-9]]
* [[Tutorial 10: Unit Test Custom Workflow|Tutorial-10]]
* [[Tutorial 11: Unit Test Custom Action|Tutorial-11]]
* [[Tutorial 12: UI Unit Test|Tutorial-12]]
* [[Tutorial 13: Console|Tutorial-13]]
* [[Tutorial 14 DevOps|Tutorial-14]]
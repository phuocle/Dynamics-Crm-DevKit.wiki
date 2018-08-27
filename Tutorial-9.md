# Task
* When a lead qualified, send an email (with an email template) notification to all team members of the current user belong to teams
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
* Finish [Tutorial 5: Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5)
* Finish [Tutorial 6: WebApiClient](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6)
* Finish [Tutorial 7: Custom Action](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7)
* Finish [Tutorial 8: Plugin and Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-8)
# Explain
This tutorial is the combine of these tutorials: [5](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5), [6](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6), [7](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7), [8](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-8) that make the final solution the customer want
1. User create a new lead then send an email to all team members
2. If user has security role "Qualify Lead", they can see the button "QUALIFY"
3. User click button "QUALIFY", it create Account and Contact then redirect to Account created
4. Process "QUALIFY" should copy field Field1, Field2, Field3 from lead to account
5. When lead qualified then send an email to all team members
# Coding
## Ribbon Workbench
1. Hide **```4```** button in the **```Homepage```** of **```Lead```** entity
    * _```Mscrm.HomepageGrid.lead.ConvertLeadAs```_
    * _```Mscrm.HomepageGrid.lead.ConvertLeadAs.Web```_
    * _```Mscrm.HomepageGrid.lead.ConvertLeadQuick```_
    * _```Mscrm.HomepageGrid.lead.ConvertLeadQuick.Web```_
2. Hide **```4```** button in the **```Form```** of **```Lead```** entity
    * _```Mscrm.Form.lead.ConvertLeadAs```_
    * _```Mscrm.Form.lead.ConvertLeadAs.Web```_
    * _```Mscrm.Form.lead.ConvertLeadQuick```_
    * _```Mscrm.Form.lead.ConvertLeadQuick.Web```_
3. Copy button 
    * _```Mscrm.Form.lead.ConvertLeadAs```_ and paste as name _```paz.Mscrm.Form.lead.ConvertLeadQuick```_
    * _```Mscrm.Form.lead.ConvertLeadQuick.Web```_ and paste as name _```paz.Mscrm.Form.lead.ConvertLeadQuick.Web```_
4. Edit **```Customise Command```** of **```2```** button _```paz.Mscrm.Form.lead.ConvertLeadQuick```_, _```paz.Mscrm.Form.lead.ConvertLeadQuick.Web```_
5. Add **```enable rule```**
    * _```Id```_: **```paz.lead.EnableRule.HasRole```**
    * CustomRule
        * _```Default```_: **```True```**
        * _```FunctionName```_: **```isNaN```**
        * _```Library```_: **```$webresource:paz_/lib/WebApiClient.js```**
    * CustomRule
        * _```FunctionName```_: **```formLead.HasRole```**
        * _```Library```_: **```$webresource:paz_/entities/Lead.js```**
        * _```String Parameter```_: **```Qualify Lead```**
6. 


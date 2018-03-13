# Scenario 
A service provider **Wooow** implement a project **Kool** with these requirements
1. [Account Name always uppercase](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1) and [don't allow user edit it](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-7).
2. [Automatic create Contact record when Account created with these mapping](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-8)
* Contact First Name = Account Name
* Contact Telephone1 = Account Telephone 1
* Contact Address Type 1 always Other
3. End user confirm Address Type 1 of Contact to Primary and also update Account Address Type 1 to Primary.
4. [End user add/edit Contact record which Job Title field have text: **developer**, automatic send an email to: admin@xxx.yyy.com](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
5. End user want view Owner Primary Email on the fly when open Account form (edit mode only). And they don't want this field save to CRM system. (this is like a reference field)
6. [In the Account form, if Industry field is [Accounting or Consumer Services] selected, field SIC Code required. Otherwise, none.](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-10)
7. All unit tests should passed and code coverage above 80%. [Link1](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2), [Link2](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4), [Link3](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-6)
8. [On Account form, field Annual Revenue always locked in header. End user want manually force update data for this field. Create a ribbon button Refresh Annual Revenue. When click this button, it automatic update latest value from Finance System for this Account to this field.](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5) 
9. [Every day, at 12:00:01 run batch jobs update Annual Revenue for all Account.](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-11)
10. [DevOps](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-12)

# Setup Dynamics 365 Crm
* A default Dynamics 365 Trial instance
* Publisher: **Wooow** - prefix: **wo** - Option Value Prefix: **50,000**
* Solution Name: **Kool** (reference to **Wooow** publisher)
* A managed solution: [ViewFetchXML_1_2_managed.zip](https://github.com/phuocle/View-FetchXML/blob/master/Solutions/ViewFetchXML_1_2_managed.zip), download and install to your Dynamics 365 Trial

# Setup Visual Studio 2015 or 2017
* Create a blank solution **Wooow.Kool.sln**

# Tutorials
All projects of tutorials should be add to solution **Wooow.Kool.sln**

* [[Tutorial 1: Plugin|Tutorial-1]]
* [[Tutorial 2: Unit Test Plugin|Tutorial-2]]
* [[Tutorial 3: Custom Workflow|Tutorial-3]]
* [[Tutorial 4: Unit Test Custom Workflow|Tutorial-4]]
* [[Tutorial 5: Custom Action|Tutorial-5]]
* [[Tutorial 6: Unit Test Custom Action|Tutorial-6]]
* [[Tutorial 7: WebResource|Tutorial-7]]
* [[Tutorial 8: Update Plugin|Tutorial-8]] from [[Tutorial 1: Plugin|Tutorial-1]]
* [[Tutorial 9: Update Unit Test Plugin|Tutorial-9]] from [[Tutorial 2: Unit Test Plugin|Tutorial-2]]
* [[Tutorial 10: Update WebResource|Tutorial-10]] from [[Tutorial 7: WebResource|Tutorial-7]]
* [[Tutorial 11: Console|Tutorial-11]]
* [[Tutorial 12: DevOps|Tutorial-12]]

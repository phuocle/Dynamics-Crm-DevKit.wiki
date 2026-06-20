# Task
* Lead can qualify by a user who has security role: _```Qualify Lead```_
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
* Finish [Tutorial 5: Custom Workflow](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-5)
# Coding
1. Open file **```Lead.js```** in the folder **```entities```** of the project **```Paz.LuckeyMonkey.WebResource```**
2. Add function **```hasRole```** and return **```HasRole```**. Please **```DON'T```** copy/paste code. Try **```typing```** to get **```intellisense```** that _```PL.DynamicsCrm.DevKit```_ support. And remember to use [View-FetchXML](https://github.com/phuocle/View-FetchXML) to copy/paste Javascript code
```javascript
...
    function hasRole(role) {
	    var fetchData = {
	        name: role
	    };
	    var fetchXml = [
    "<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='true'>",
    "  <entity name='systemuser'>",
    "    <attribute name='systemuserid'/>",
    "    <filter type='and'>",
    "      <condition attribute='systemuserid' operator='eq-userid'/>",
    "    </filter>",
    "    <link-entity name='systemuserroles' from='systemuserid' to='systemuserid' visible='false' intersect='true'>",
    "      <link-entity name='role' from='roleid' to='roleid' alias='ae'>",
    "        <filter type='and'>",
    "          <condition attribute='name' operator='eq' value='", fetchData.name, "'/>",
    "        </filter>",
    "      </link-entity>",
    "    </link-entity>",
    "  </entity>",
    "</fetch>",
	    ].join("");
	    var req = new LuckeyMonkey.WebApi.RetrieveRequest();
	    req.async = false;
	    req.fetchXml = fetchXml;
	    req.entityName = "systemuser";
	    var res = WebApiClient.Retrieve(req);
	    if (res.value.length === 0) return false;
	    return true;
	}
	return {
		OnLoad: onLoad,
		OnSave: onSave,
                HasRole: hasRole,
		__SubjectAddOnChange__: SubjectAddOnChange,
		__PhoneAddOnChange__: PhoneAddOnChange
	};
...
```
3. Open file **```Lead.test.js```** in the folder **```test```** of the project **```Paz.LuckeyMonkey.WebResource```**
4. Add these test method bellow
```javascript
...
        it("formLead.HasRole('Qualify Lead')", function () {
            //setup
            var data = {
                "@odata.context": "http://fakeurl.com/api/data/v8.0/$metadata#systemusers(systemuserid,ownerid)",
                "value": [{
                    "@odata.etag": "W/\"320689\"",
                    "systemuserid": "59046ca1-5579-e811-80dc-000d3aa2cf16",
                    "ownerid": "59046ca1-5579-e811-80dc-000d3aa2cf16"
                }]
            };
            server.RespondWith("Qualify Lead", data);
            //call
            var hasRole = formLead.HasRole("Qualify Lead");
            //result
            expect(hasRole).toBe(true);
        });
        it("formLead.HasRole('System Administrator')", function () {
            var data = {
                "@odata.context": "http://fakeurl.com/api/data/v8.0/$metadata#systemusers(systemuserid,ownerid)",
                "value": []
            };
            server.RespondWith("System Administrator", data);
            //call
            var hasRole = formLead.HasRole("System Administrator");
            //result
            expect(hasRole).toBe(false);
        });
...
```
5. **```Run JS Tests```** and you get the result bellow
```text
------ Test started: File: C:\src\github\Dynamics-Crm-DevKit\tutorials\Paz.LuckeyMonkey.WebResource\test\Lead.test.js ------
4 passed, 0 failed, 4 total (chutzpah).

========== Total Tests: 4 passed, 0 failed, 4 total ==========
```
5. Check-in all files to your source control
6. You finished this tutorial
## Summary
This tutorial, you know howto
* Use library **```WebApiClient```**
* **```Unit test Javascript```** with **```sinon```**
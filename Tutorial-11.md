# Task
* Every day, at 12:00:01 run batch jobs update **```Annual Revenue```** for all **```Account```**
# Coding
1. Add ```PL.DynamicsCrm.DevKit``` -> [```12. C# Console Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Console-Project-Template) to solution.
    * A popup form opened.
    * Select saved connection or create new connection.
    * Leave blank in project name.
    * Click **```OK```**
    * ```PL.DynamicsCrm.DevKit``` created console project name: **```Wooow.Kool.Console```**
2. Open **```Program.cs```** and edit code here
```csharp
namespace Wooow.Kool.Console
{
    public class Program
    {
        static void Main(string[] args)
        {
            var fetchXml = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='account'>
    <attribute name='accountid'/>
    <attribute name='accountnumber'/>
    <order attribute='accountnumber' descending='false'/>
  </entity>
</fetch>
";
            var rows = AppSettings.CrmService.RetrieveMultiple(new FetchExpression(fetchXml));
            foreach(var entity in rows.Entities)
            {
                var account = new Account(entity);
                if (account.AccountNumber == null) continue;
                var request = new OrganizationRequest("wo_AnnualRevenue");
                request["AccountNumber"] = account.AccountNumber;
                var response = AppSettings.CrmService.Execute(request);
            }
        }
    }
}
``` 
3. Rebuild solution without errors.
4. Build solution in **```Release```** mode.
5. Upload all file in folder: **```\Release\exe\Wooow.Kool.Console\*.*```** to production server.
6. Setup **```Task Scheduler```** for this console app run everyday at 12:00:01

Your **```Solution Explorer```** after you finished this tutorial

![Finished Tutorial 11](https://github.com/phuocle/Dynamics-Crm-DevKit/blob/master/wiki/images/tutorials/11/finished.png)
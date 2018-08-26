# Task
* When lead created, send an email (with an email template) notification to all team members of the current user belong to teams
# Prerequisites
* Finish [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1)
* Finish [Tutorial 2: Unit Test Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-2)
* Finish [Tutorial 3: WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-3)
* Finish [Tutorial 4: Unit Test WebResource](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-4)
# Coding
### Break down tasks
* A custom workflow get all team members of the current user belong to teams
* A custom workflow send email with email template for all team members of current record
### RetrieveUsers
1. Add _```New Project```_ [```04. C# Workflow Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Workflow-Project-Template) to solution.
    * A popup form _```Add new Workflow Project```_ opened
    * Click button **```><```** to create/select a Dynamics 365 connection
    * After connected _```PL.DynamicsCrm.DevKit```_ loaded all entities and bind to dropdown _```Project Name```_
    * Checkbox **```Others```** should be checked
    * Keep the text box _```Project Name```_ empty
    * Select **```9.0.2.4```** in the _```Crm Version```_ _```PL.DynamicsCrm.DevKit```_ get all ```Microsoft.CrmSdk.CoreAssemblies``` version from _```NuGet```_
    * Select **```4.5.2```** in the _```.Net version```_     
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created workflow project name: **```Paz.LuckeyMonkey.Workflow```**
2. Rebuild solution to restore _```NuGet```_ packages   
3. Add [```01. C# Late Bound Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Late-Bound-Class-Item-Template) **```SystemUser```** to **```Entities```** folder of **```Paz.LuckeyMonkey.Shared```** project. If you don't know how, please check again the [Tutorial 1: Plugin](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Tutorial-1) 
4. Add _```New Item```_ [```03. C# Workflow Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Workflow-Item-Template) to **```Paz.LuckeyMonkey.Workflow```** project
    * A popup form opened
    * Enter **```RetrieveUsers```** to texbox _```Class Name```_
    * Click **```OK```**
    * _```PL.DynamicsCrm.DevKit```_ created workflow class: **```RetrieveUsers```**
5. Edit the **```RetrieveUsers.cs```** like bellow
```CSharp
    public class RetrieveUsers : CodeActivity
    {
        [Output("UserIds")]
        [RequiredArgument]
        public OutArgument<string> UserIds { get; set; }

        protected override void Execute(CodeActivityContext executionContext)
        {
            var workflowContext = executionContext.GetExtension<IWorkflowContext>();
            var serviceFactory = executionContext.GetExtension<IOrganizationServiceFactory>();
            var service = serviceFactory.CreateOrganizationService(workflowContext.UserId);
            var tracing = executionContext.GetExtension<ITracingService>();
            ExecuteWorkflow(executionContext, workflowContext, serviceFactory, service, tracing);
        }

        private void ExecuteWorkflow(CodeActivityContext executionContext, IWorkflowContext workflowContext, IOrganizationServiceFactory serviceFactory, IOrganizationService service, ITracingService tracing)
        {
            Debugger.Trace(tracing, "Begin Execute Workflow: RetrieveUsers");
            //YOUR CUSTOM-WORKFLOW-CODE GO HERE
            var fetchXml = $@"
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='true'>
  <entity name='systemuser'>
    <attribute name='systemuserid'/>
    <link-entity name='teammembership' from='systemuserid' to='systemuserid' visible='false' intersect='true'>
      <link-entity name='team' from='teamid' to='teamid' alias='aa'>
        <link-entity name='teammembership' from='teamid' to='teamid' visible='false' intersect='true'>
          <link-entity name='systemuser' from='systemuserid' to='systemuserid' alias='ab'>
            <filter type='and'>
              <condition attribute='systemuserid' operator='eq-userid'/>
            </filter>
          </link-entity>
        </link-entity>
      </link-entity>
    </link-entity>
  </entity>
</fetch>
";
            var users = service.RetrieveAll<SystemUser>(fetchXml);
            var userIds = string.Join(";",
                users
                .Where(u => u.Id != workflowContext.InitiatingUserId)
                .Select(u => u.Id).Distinct().ToList());
            UserIds.Set(executionContext, userIds);

            Debugger.Trace(tracing, "End Execute Workflow: RetrieveUsers");
        }
    }
```
**```NOTED```** Remember to use [View-FetchXML](https://github.com/phuocle/View-FetchXML) to copy/paste code
6. Open file **```PL.DynamicsCrm.DevKit.Cli.json```** by Notepad and edit these information in section: **```workflows.profile = "DEBUG"```**
    * ```workflows.solution = "LuckeyMonkey"```
    * ```workflows.includefiles = "Paz.LuckeyMonkey.*.dll"```
7. Run **```deploy.bat```** of project **```Paz.LuckeyMonkey.Workflow```**
8. 
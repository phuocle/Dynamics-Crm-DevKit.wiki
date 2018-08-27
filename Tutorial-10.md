# Task
* Create Unit Test Custom Workflow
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
# Coding
1. Add _```New Project```_ [```06. C# Test Project```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/Test-Project-Template) **```Paz.LuckeyMonkey.Workflow.Test```** to your solution 
2. Add _```New Item```_ [```05. C# Test Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Item-Template) **```RetrieveUsersTest```** to **```Paz.LuckeyMonkey.Workflow.Test```** project
3. Edit **```RetrieveUsersTest.cs```**
```CSharp
    [TestClass]
    public class RetrieveUsersTest
    {
        public static XrmFakedContext Context { get; set; }
        public static XrmFakedWorkflowContext WorkflowContext { get; set; }

        [ClassInitialize()]
        public static void ClassInit(TestContext context)
        {
            Context = new XrmFakedContext();
            WorkflowContext = Context.GetDefaultWorkflowContext();
        }

        [TestMethod]
        public void RetrieveUsers_Test_01()
        {
            var CURRENT_USER_ID = Guid.Parse("{10000000-0000-0000-0000-000000000000}");
            var USER_ID_1 = Guid.Parse("{00000000-0000-0000-0000-000000000001}");
            var USER_ID_2 = Guid.Parse("{00000000-0000-0000-0000-000000000002}");
            var USER_ID_3 = Guid.Parse("{00000000-0000-0000-0000-000000000003}");
            var USER_ID_4 = Guid.Parse("{00000000-0000-0000-0000-000000000004}");
            var USER_ID_5 = Guid.Parse("{00000000-0000-0000-0000-000000000005}");
            var TEAM_ID_1 = Guid.Parse("{00000000-0000-0000-0000-00000000000A}");
            var TEAM_ID_2 = Guid.Parse("{00000000-0000-0000-0000-00000000000B}");
            var TEAM_ID_3 = Guid.Parse("{00000000-0000-0000-0000-00000000000C}");
            //setup
            //TEAM_ID_1 = CURRENT_USER_ID, USER_ID_1, USER_ID_2, USER_ID_3
            //TEAM_ID_2 = CURRENT_USER_ID, USER_ID_3, USER_ID_4
            //TEAM_ID_3 = USER_ID_1, USER_ID_5
            var currentUser = new Entity("systemuser", CURRENT_USER_ID);
            var user1 = new Entity("systemuser", USER_ID_1);
            var user2 = new Entity("systemuser", USER_ID_2);
            var user3 = new Entity("systemuser", USER_ID_3);
            var user4 = new Entity("systemuser", USER_ID_4);
            var user5 = new Entity("systemuser", USER_ID_5);
            var team1 = new Entity("team", TEAM_ID_1);
            team1["isdefault"] = false;
            var team2 = new Entity("team", TEAM_ID_2);
            team2["isdefault"] = false;
            var team3 = new Entity("team", TEAM_ID_3);
            team2["isdefault"] = false;
            Context.ProxyTypesAssembly = Assembly.GetAssembly(typeof(ProxyTypesAssembly));
            Context.Data.Clear();
            Context.Initialize(new List<Entity>() {
                currentUser, user1, user2, user3, user4, user5,
                team1, team2, team3
            });
            Context.AddRelationship("teammembership", new XrmFakedRelationship()
            {
                RelationshipType = XrmFakedRelationship.enmFakeRelationshipType.ManyToMany,
                IntersectEntity = "teammembership",
                Entity1Attribute = "systemuserid",
                Entity1LogicalName = "systemuser",
                Entity2Attribute = "teamid",
                Entity2LogicalName = "team"
            });
            Context.GetFakedOrganizationService().Associate("team", TEAM_ID_1, new Relationship("teammembership"), new EntityReferenceCollection() {
                currentUser.ToEntityReference(),
                user1.ToEntityReference(),
                user2.ToEntityReference(),
                user3.ToEntityReference()
            });
            Context.GetFakedOrganizationService().Associate("team", TEAM_ID_2, new Relationship("teammembership"), new EntityReferenceCollection() {
                currentUser.ToEntityReference(),
                user3.ToEntityReference(),
                user4.ToEntityReference()
            });
            Context.GetFakedOrganizationService().Associate("team", TEAM_ID_3, new Relationship("teammembership"), new EntityReferenceCollection() {
                user1.ToEntityReference(),
                user5.ToEntityReference()
            });
            Context.CallerId = currentUser.ToEntityReference();
            WorkflowContext.InitiatingUserId = CURRENT_USER_ID;
            //Call workflow
            var inputs = new Dictionary<string, object>() { };
            var result = Context.ExecuteCodeActivity<RetrieveUsers>(WorkflowContext, inputs);
            var userIds = (string)result["UserIds"];
            //Check
            Assert.AreEqual(userIds, $"{USER_ID_1};{USER_ID_2};{USER_ID_3};{USER_ID_4}");
        }
    }
```
4. Add _```New Item```_ [```05. C# Test Class```](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/CSharp-Test-Item-Template) **```SendUsersMailTest```** to **```Paz.LuckeyMonkey.Workflow.Test```** project
5. Edit **```SendUsersMailTest.cs```**
```CSharp
```
6. Check-in all files to your source control
7. You finished this tutorial
## Summary
This tutorial, you know howto
* Using **```FakeXrmEasy```** framework testing
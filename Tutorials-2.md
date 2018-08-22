##  Scenario
A service provider **Paz** implement a project **LuckeyMonkey** with these requirements
1. Lead can be import by Excel file and make sure the subject always uppercase after lead imported.
2. When creating lead, subject field always uppercase. But when editing, it cannot edit.
3. When creating/editing lead, if user enter Business Phone they should be enter Mobile Phone too and vice versa. Otherwise, 2 fields can be blank.
4. When lead created, send an email (with an email template) notification to all team members of the current user belong to teams. 
5. Lead can qualify by a user who has security role: "Qualify Lead"
6. Qualify lead don't create Opportunity, create Account and move to Account page after success qualified.
7. Lead have 3 custom fields: LEAD_FIELD1, LEAD_FIELD2, LEAD_FIELD3 mapping correspond with 3 custom fields: ACC_FIELD1, ACC_FIELD2, ACC_FIELD3 in Account. When lead qualified, make sure 3 custom fields should copy from lead to account.
7. When a lead qualified, send an email (with an email template) notification to all team members of the current user belong to teams.

## And
1. Javascript code, C# code should have a unit test
2. Unit test should passed and code coverage >= 90%
3. It better, if team has UI automation test and passed.
4. It better, if team has DevOps for CI/CD
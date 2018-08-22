# Scenario
A service provider **Paz** implement a project **LuckeyMonkey** with these requirements
1. Lead subject always uppercase and don't allow edit after create. 
2. Lead can be import by Excel file and make sure the subject always uppercase.
3. When lead created, send an email notification to all team members the current user belong to teams. 
* TEAM_1: CURRENT_USER, USER_1, USER_2
* TEAM_2: USER_3, CURRENT_USER
* TEAM_3: USER_2, USER_4

=> send an email notification to users: USER_1, USER_2, USER_3 when lead created by CURRENT_USER

4. When creating/editing lead, if user enter Business Phone they should be enter Mobile Phone too and vice versa. Otherwise, 2 fields can be blank.
5. 

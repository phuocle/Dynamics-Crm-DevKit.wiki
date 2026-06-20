### Description
Dataverse unit test project preconfigured with FakeXrmEasy and MSTest.

## Visual Studio Display Name

`09. Test Project`

## Purpose

Use this template for server-side unit tests around plugins, workflows, custom APIs, data provider logic, and shared Dataverse code.

## Technology

- FakeXrmEasy v9.
- MSTest.
- Bogus for test data generation.
- NSubstitute for mocking.
- DynamicsCrm.DevKit analyzers.

## Requirements

- Shared Project for generated entities and common code.
- ProxyTypes Project when early-bound classes are used.
- Shared Test Project for reusable test utilities.

## When To Use

- Test plugin execution logic without connecting to Dataverse.
- Test custom workflow or custom API behavior.
- Build repeatable regression tests for server-side business rules.

## Related

- [Shared Test Project Template](Shared-Test-Project-Template)
- [C# Test Item Template](CSharp-Test-Item-Template)

### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```06. C# Test Project```

![Shared-Project-Template](images/projects/06.test.png)

### Project convention name

```[SolutionName].[ProjectType].Test.csproj```

### E.g.:
```
ABC.sln -> ABC.Plugin.Contact.Test.csproj
ABC.DEF.sln -> ABC.DEF.CustomAction.Test.csproj
ABC.DEF.IJK.sln -> ABC.DEF.IJK.Workflow.Contact.Test.csproj
```

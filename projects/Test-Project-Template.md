Dataverse unit test project preconfigured with FakeXrmEasy and MSTest.

## Visual Studio Display Name

`09. Test Project`

## Purpose

Use this template for server-side unit tests around plugins, workflows, custom APIs, data provider logic, and shared Dataverse code.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```09. Test Project```

![Test Project Template](images/projects/06.test.png)

## Project convention name

```[SolutionName].[ProjectType].Test```

The wizard inserts the extra name segment before the `.Test` suffix.

```
ABC.sln -> ABC.Plugin.Contact.Test (entered project name: Plugin.Contact)
ABC.DEF.sln -> ABC.DEF.CustomAction.Test
ABC.DEF.IJK.sln -> ABC.DEF.IJK.Workflow.Contact.Test
```

## Technology

- FakeXrmEasy v9 packages (2.x version line).
- MSTest.
- Bogus for test data generation.
- NSubstitute for mocking.
- DynamicsCrm.DevKit analyzers.
- .NET Framework 4.6.2.

## Project references

The generated project references the solution's ProxyTypes project and imports the Shared and Shared Test projects, so tests can use early-bound classes and the shared test helpers directly.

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
- [ProxyTypes Project Template](ProxyTypes-Project-Template)
- [C# Test Item Template](CSharp-Test-Item-Template)

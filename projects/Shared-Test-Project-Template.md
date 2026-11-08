Shared test utilities project for Dataverse unit testing.

## Visual Studio Display Name

`07. Shared Test Project`

## Purpose

Use this template as the reusable test infrastructure layer for Dataverse test projects. It contains helpers for FakeXrmEasy setup, plugin context creation, trace capture, test data loading, and common test GUIDs.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```07. Shared Test Project```

## Project convention name

```[SolutionName].Shared.Test```

The project name is fixed to the solution name — the wizard does not allow an extra name segment.

```
ABC -> ABC.Shared.Test
ABC.DEF -> ABC.DEF.Shared.Test
```

## Generated Files

| File | Purpose |
|---|---|
| `Shared.shproj` + `Shared.projitems` | Shared project container and item list, imported by the Test project. |
| `FakeXrmEasyTestBase.cs` | Base class for FakeXrmEasy tests. |
| `Lib/PluginContextBuilder.cs` | Fluent builder for plugin execution contexts. |
| `Lib/FakerHelper.cs` | Test data generation helpers using Bogus. |
| `Lib/TestHelper.cs` | Common test helper methods. |
| `Lib/TestTracingService.cs` | Captures `ITracingService` output. |
| `Lib/TestDataLoader.cs` | Loads DevKitJson test data into FakeXrmEasy. |
| `Lib/Extension.cs` | Test extension methods. |
| `Lib/Guids.cs` | Centralized GUID values for tests. |
| `Executor/CalculateRollupFieldRequestExecutor.cs` | FakeXrmEasy executor for rollup calculations. |
| `README.md` | Project-local notes. |

## When To Use

- Create reusable test infrastructure shared by multiple test projects.
- Test plugins, workflows, custom APIs, and shared Dataverse logic.
- Load plugin trace log JSON or generated test data into FakeXrmEasy.

## Related

- [Test Project Template](Test-Project-Template)
- [C# Test Item Template](CSharp-Test-Item-Template)

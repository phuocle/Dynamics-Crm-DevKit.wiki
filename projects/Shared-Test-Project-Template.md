Shared test utilities project for Dataverse unit testing.

## Visual Studio Display Name

`07. Shared Test Project`

## Purpose

Use this template as the reusable test infrastructure layer for Dataverse test projects. It contains helpers for FakeXrmEasy setup, plugin context creation, trace capture, test data loading, and common test GUIDs.

## Generated Files

| File | Purpose |
|---|---|
| `FakeXrmEasyTestBase.cs` | Base class for FakeXrmEasy tests. |
| `PluginContextBuilder.cs` | Fluent builder for plugin execution contexts. |
| `FakerHelper.cs` | Test data generation helpers using Bogus. |
| `TestHelper.cs` | Common test helper methods. |
| `TestTracingService.cs` | Captures `ITracingService` output. |
| `TestDataLoader.cs` | Loads DevKitJson test data into FakeXrmEasy. |
| `Extension.cs` | Test extension methods. |
| `Guids.cs` | Centralized GUID values for tests. |
| `CalculateRollupFieldRequestExecutor.cs` | FakeXrmEasy executor for rollup calculations. |

## When To Use

- Create reusable test infrastructure shared by multiple test projects.
- Test plugins, workflows, custom APIs, and shared Dataverse logic.
- Load plugin trace log JSON or generated test data into FakeXrmEasy.

## Related

- [Test Project Template](Test-Project-Template)
- [C# Test Item Template](CSharp-Test-Item-Template)

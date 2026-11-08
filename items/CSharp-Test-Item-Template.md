Generates a C# unit test class for a registered Dataverse server-side class.

## Visual Studio Display Name

`09. C# Test Class`

## Purpose

Use this item template inside a Test Project to scaffold a FakeXrmEasy-based unit test for a plugin, custom action handler, custom API handler, or workflow activity. DevKit discovers candidate classes from the target test project by reading their `CrmPluginRegistration` attributes, so the test targets the exact registered step.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Plugin | Registered server-side classes discovered in the selected test project, with their entity, message, stage, and execution mode. |
| Class | Auto-suggested from the selected plugin and free to edit. The generated file always ends with `Test`. |
| Template | The default T4 template or one of your saved custom templates. |

## Generated Files

| File | Purpose |
|---|---|
| `{Class}Test.cs` | FakeXrmEasy test scaffold targeting the selected registration. |

## When To Use

- Unit test plugin, workflow, custom action, or custom API logic without connecting to Dataverse.
- Start from a scaffold that already knows the target entity, message, stage, and execution mode.
- Keep test naming consistent with the `Test` suffix convention.

## Related

- [Test Project Template](Test-Project-Template)
- [Shared Test Project Template](Shared-Test-Project-Template)
- [C# Test T4](CSharp-Test-Item-Template-Customize)

Generates a C# UI automation test class for Dataverse model-driven apps.

## Visual Studio Display Name

`10. C# Ui Test Class`

## Purpose

Use this item template inside a Ui Test Project to scaffold a browser-based test class built on EasyRepro. The generated class drives a model-driven app through real browser sessions using the credentials and settings from the project's `TestSettings.cs`.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Class | The test class base name. The generated file always ends with `Test`. |
| Template | The default T4 template or one of your saved custom templates. |

## Generated Files

| File | Purpose |
|---|---|
| `{Class}Test.cs` | EasyRepro UI test scaffold. |

## When To Use

- Automate model-driven app forms, business process flows, and navigation.
- Build repeatable UI regression tests with EasyRepro and Selenium.
- Start UI tests from a consistent team-standard shape via a custom T4 template.

## Related

- [Ui Test Project Template](Ui-Test-Project-Template)
- [C# Ui Test T4](CSharp-Ui-Test-Item-Template-Customize)

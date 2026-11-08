Generates a C# Dataverse plugin class with registration metadata in code.

## Visual Studio Display Name

`04. C# Plugin Class`

## Purpose

Use this item template when implementing a Dataverse `IPlugin`. The scaffold is generated from a T4 template using the wizard selections, includes tracing and execution context plumbing, and stamps a `CrmPluginRegistration` attribute on the class so deployment is code-first through the DevKit CLI.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities loaded from the connected environment, ordered by logical name. |
| Message | SDK messages registered for the selected entity (for example `Create`, `Update`, `SetState`). |
| Stage | `PreValidation`, `PreOperation`, or `PostOperation`. |
| Execution | `Synchronous` or `Asynchronous`. Pre-validation and pre-operation lock the execution to synchronous. |
| Class | Auto-suggested as `{Stage}{Entity}{Message}{Execution}` (for example `PreAccountCreateSync`) and free to edit. |
| Template | The default T4 template or one of your saved custom templates. |

The **CUSTOM** button opens the template editor for the selected template with the current dialog selections as context.

## Generated Files

| File | Purpose |
|---|---|
| `{Class}.cs` | Plugin class scaffold with `CrmPluginRegistration` attribute. The step order is appended to the file name only when it is greater than `1`. |

## When To Use

- Implement plug-in business logic for a specific entity and message.
- Register steps in code with `CrmPluginRegistration` instead of the Plug-in Registration tool.
- Start from a consistent, team-standard plugin shape via a custom T4 template.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Plugin T4](CSharp-Plugin-Item-Template-Customize)
- [CLI server command](cli-server)

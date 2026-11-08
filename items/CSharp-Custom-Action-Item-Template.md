Generates a C# Dataverse custom action handler class.

## Visual Studio Display Name

`05. C# Custom Action Class`

## Purpose

Use this item template when implementing the handler for a Dataverse custom action (custom process message). The scaffold is generated from a T4 template and includes a `CrmPluginRegistration` attribute carrying the action registration.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities from the connected environment plus a `None` entry for global custom actions. |
| Message | Custom actions defined for the selected entity, or all global actions when `None` is selected. |
| Stage | `PreValidation`, `PreOperation`, or `PostOperation`. Pre-validation and pre-operation lock the execution to synchronous. |
| Execution | `Synchronous` or `Asynchronous`. |
| Class | Auto-suggested from stage, entity, message, and execution, and free to edit. |
| Template | The default T4 template or one of your saved custom templates. |

## Generated Files

| File | Purpose |
|---|---|
| `{Class}.cs` | Custom action handler scaffold with `CrmPluginRegistration` attribute. The step order is appended to the file name only when it is greater than `1`. |

## When To Use

- Implement server-side logic behind a custom action message.
- Handle bound (entity-scoped) and global custom actions from one project.
- Deploy action steps through the DevKit CLI with code-first registration.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Custom Action T4](CSharp-Custom-Action-Item-Template-Customize)
- [CLI server command](cli-server)

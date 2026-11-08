Generates a C# Dataverse custom workflow activity class.

## Visual Studio Display Name

`07. C# Workflow Class`

## Purpose

Use this item template when implementing a custom workflow activity. The scaffold is generated from a T4 template with tracing and service plumbing, and carries the `CrmPluginRegistration` attribute so the workflow activity deploys code-first through the DevKit CLI.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Class | The workflow activity class name. |
| Template | The default T4 template or one of your saved custom templates. |

Workflow activities are not bound to a single entity, message, stage, or execution mode at generation time, so the dialog only asks for the class name. Input and output parameters are declared on the class with the standard CRM workflow activity attributes.

## Generated Files

| File | Purpose |
|---|---|
| `{Class}.cs` | Custom workflow activity scaffold with `CrmPluginRegistration` attribute. The step order is appended to the file name only when it is greater than `1`. |

## When To Use

- Implement custom workflow activities for Dataverse processes.
- Deploy workflow activities through the DevKit CLI with code-first registration.
- Share input/output parameter patterns across a team via a custom T4 template.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Workflow T4](CSharp-Workflow-Item-Template-Customize)
- [CLI server command](cli-server)

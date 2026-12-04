Generates a C# Dataverse Custom API handler class.

## Visual Studio Display Name

`06. C# Custom Api Class`

## Purpose

Use this item template when implementing a Dataverse Custom API with an `IPlugin` handler. The scaffold includes tracing, execution context access, bound/unbound target support, input/output parameter handling, and configuration placeholders. The class carries a `CrmPluginRegistration` attribute so the Custom API deploys code-first through the DevKit CLI.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities from the connected environment plus a `None` entry for unbound Custom APIs. |
| Message | Custom APIs defined for the selected entity, or all unbound APIs when `None` is selected. |
| Class | Auto-suggested as `{Message}Request` and free to edit. |

Custom API generation has no stage or execution fields because Custom API steps are defined on the Custom API record itself.

## Generated Files

| File | Purpose |
|---|---|
| `{Class}.cs` | Custom API handler scaffold with `CrmPluginRegistration` attribute. The step order is appended to the file name only when it is greater than `1`. |

## When To Use

- Implement business logic for a Dataverse Custom API.
- Read Custom API input parameters and write output parameters.
- Build server-side operations that are invoked through Dataverse messages or Web API.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Custom Api T4](CSharp-Custom-Api-Item-Template-Customize)
- [Custom API MCP docs](mcp_manage_logic) for `resource='custom_api'`

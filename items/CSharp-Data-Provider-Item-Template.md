Generates C# classes for a Dataverse custom data provider.

## Visual Studio Display Name

`08. C# Data Provider Class`

## Purpose

Use this item template when implementing a virtual table custom data provider. It creates operation classes for the standard data provider messages: retrieve, retrieve multiple, create, update, and delete.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Data Source | Virtual table data sources configured in the connected environment. The selected data source logical name drives the generated classes. |

The data provider dialog has no class, template, stage, or execution fields — DevKit always generates the full set of five operation classes with fixed names.

## Generated Files

| File | Purpose |
|---|---|
| `Retrieve.cs` | Retrieve operation scaffold. |
| `RetrieveMultiple.cs` | RetrieveMultiple operation scaffold. |
| `Create.cs` | Create operation scaffold. |
| `Update.cs` | Update operation scaffold. |
| `Delete.cs` | Delete operation scaffold. |

## When To Use

- Implement virtual table provider operations.
- Add a full set of CRUD operation handlers to a server project.
- Keep data provider operation logic split by Dataverse message.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Data Provider T4](CSharp-Data-Provider-Item-Template-Customize)
- [CLI server command](cli-server)

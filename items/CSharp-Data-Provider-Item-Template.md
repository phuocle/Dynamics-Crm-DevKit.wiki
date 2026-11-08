Generates C# classes for a Dataverse custom data provider.

## Visual Studio Display Name

`08. C# Data Provider Class`

## Purpose

Use this item template when implementing a virtual table custom data provider. It creates operation classes for the standard data provider messages.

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
- [CLI dataprovider command](cli-dataprovider-deprecated) (deprecated — use `devkit server`)

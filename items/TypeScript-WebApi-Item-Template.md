Generates TypeScript files for Dataverse Web API client code.

## Visual Studio Display Name

`14. TypeScript WebApi`

## Purpose

Use this item template to add typed Web API client scaffolding to a TypeScript web resource project.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities loaded from the connected environment, ordered by logical name. The selected entity schema name becomes the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Entity}.webapi.ts` | Typed Web API helper scaffold. |
| `{Entity}.ts` | Main TypeScript implementation file. |

## When To Use

- Call Dataverse Web API from TypeScript web resources.
- Generate typed request/response helpers from Dataverse metadata.
- Keep Web API code separate from form event handlers.

## Related

- [WebResource TypeScript Project Template](WebResource-TypeScript-Project-Template)
- [JavaScript WebApi Item Template](JavaScript-WebApi-Item-Template)
- [CLI generator command](cli-generator)

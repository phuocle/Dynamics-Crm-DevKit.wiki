Generates TypeScript files for a Dataverse model-driven app form.

## Visual Studio Display Name

`13. TypeScript Form`

## Purpose

Use this item template when form scripting should be written in TypeScript. It creates a typed form scaffold that works with the TypeScript WebResource project and generated Dataverse form definitions.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities loaded from the connected environment, ordered by logical name. The selected entity schema name becomes the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Entity}.form.ts` | Typed form helper scaffold. |
| `{Entity}.ts` | Main TypeScript implementation file. |

## When To Use

- Add TypeScript form logic to a web resource project.
- Use generated form typings for safer form context access.
- Build scripts through the TypeScript/esbuild project pipeline.

## Related

- [WebResource TypeScript Project Template](WebResource-TypeScript-Project-Template)
- [JavaScript Form Item Template](JavaScript-Form-Item-Template)
- [CLI generator command](cli-generator)

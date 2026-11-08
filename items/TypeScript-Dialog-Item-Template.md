Generates TypeScript files for a Dataverse dialog web resource.

## Visual Studio Display Name

`15. TypeScript Dialog`

## Purpose

Use this item template to build dialog web resources with TypeScript and typed dialog helper interfaces.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Dialog | Dialog forms defined in the connected environment. The selected dialog form name becomes the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Dialog}.dialog.ts` | Dialog-specific TypeScript scaffold. |
| `{Dialog}.ts` | Main TypeScript implementation file. |

## When To Use

- Build custom dialog web resources in TypeScript.
- Use typed dialog controls and helper interfaces.
- Keep dialog logic separate from form scripts.

## Related

- [JavaScript Dialog Item Template](JavaScript-Dialog-Item-Template)
- [WebResource TypeScript Project Template](WebResource-TypeScript-Project-Template)

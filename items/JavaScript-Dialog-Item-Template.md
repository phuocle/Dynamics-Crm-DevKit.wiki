Generates JavaScript files for a Dataverse dialog web resource.

## Visual Studio Display Name

`16. JavaScript Dialog`

## Purpose

Use this item template to create a JavaScript dialog script with typed dialog helpers. It is intended for custom dialog web resources in model-driven apps.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Dialog | Dialog forms defined in the connected environment. The selected dialog form name becomes the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Dialog}.dialog.js` | Dialog-specific JavaScript scaffold. |
| `{Dialog}.js` | Main JavaScript implementation file. |
| `{Dialog}.d.ts` | Type declaration file for IntelliSense. |

## When To Use

- Build a JavaScript dialog web resource.
- Add typed helper interfaces around dialog controls.
- Keep dialog code separate from form scripts.

## Related

- [TypeScript Dialog Item Template](TypeScript-Dialog-Item-Template)
- [WebResource Project Template](WebResource-Project-Template)

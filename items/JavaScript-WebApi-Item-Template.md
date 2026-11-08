Generates JavaScript files for typed Dataverse Web API client code.

## Visual Studio Display Name

`03. Javascript WebApi`

## Purpose

Use this item template to add Web API client scaffolding to a plain JavaScript WebResource project. The scaffold wraps the selected entity's Web API endpoint with typed helpers built on `devkit.js`, so create, read, update, and delete calls use IntelliSense-friendly functions instead of raw `XMLHttpRequest` or `fetch` code.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities loaded from the connected environment, ordered by logical name. The selected entity schema name becomes the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Entity}.js` | Main JavaScript implementation file. |
| `{Entity}.webapi.js` | Generated typed Web API helper for the selected entity. |
| `{Entity}.d.ts` | Type declaration file for IntelliSense. |

## When To Use

- Call Dataverse Web API from JavaScript web resources.
- Generate typed request helpers from Dataverse metadata.
- Keep Web API code separate from form event handlers.

## Related

- [WebResource Project Template](WebResource-Project-Template)
- [TypeScript WebApi Item Template](TypeScript-WebApi-Item-Template)
- [JavaScript Form Item Template](JavaScript-Form-Item-Template)
- [CLI generator command](cli-generator)

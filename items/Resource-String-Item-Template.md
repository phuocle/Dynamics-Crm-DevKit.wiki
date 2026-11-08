Creates a `.resx` resource file for shared strings.

## Visual Studio Display Name

`11. Resource String`

## Purpose

Use this item template to centralize strings used by plugins, custom APIs, workflows, tests, or client scripts.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Resource | The base name of the resource file and class. |
| Language | One of the languages provisioned in the connected environment. The language code becomes part of the file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Resource}.{LanguageCode}.resx` | .NET resource file for the selected language, for example `MyResource.1033.resx`. An order suffix is appended when needed. |

## When To Use

- Store messages, labels, or error strings in one place.
- Prepare server-side code for localization.
- Share text resources across multiple server-side item templates.

## Related

- [Server Project Template](Server-Project-Template)
- [C# Plugin Item Template](CSharp-Plugin-Item-Template)

Generates a late-bound Dataverse entity class pair: a hand-editable partial class and a generated companion file.

## Visual Studio Display Name

`01. C# Late Bound Class`

## Purpose

Use this item template to get typed access to a Dataverse entity without early-bound proxy types. DevKit generates constants for the entity logical name, attributes, relationships, and option sets, split across two files so you can extend the class without touching generated code.

## Wizard Dialog

| Field | Meaning |
|---|---|
| Entity | Entities loaded from the connected environment, ordered by logical name. The selected entity schema name becomes the class and file name. |

## Generated Files

| File | Purpose |
|---|---|
| `{Entity}.cs` | Hand-editable partial class for your own helpers and extensions. |
| `{Entity}.generated.cs` | Generated constants and helpers, nested under `{Entity}.cs` in Solution Explorer. |

## Regeneration

Running the item template again for the same entity is safe:

- `{Entity}.generated.cs` is refreshed in place with the latest entity metadata.
- `{Entity}.cs` is never overwritten, so your custom code is preserved.
- An existing `{Entity}.cs` created by hand is normalized from `public partial class` to `internal partial class` so it merges with the generated partial.

The status bar reports `{Entity}.generated.cs up to date!!!` when the generated file already matches the current metadata.

## When To Use

- Work with entities that have no early-bound proxy types generated.
- Keep entity attribute names, option sets, and relationship names in one typed place.
- Refresh generated metadata after schema changes without losing custom code.

## Related

- [Shared Project Template](Shared-Project-Template)
- [ProxyTypes Project Template](ProxyTypes-Project-Template)
- [CLI generator command](cli-generator)

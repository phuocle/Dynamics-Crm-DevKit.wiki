## Purpose

`devkit report` groups all report operations behind one command, selected by
`--type`: `dataset` (manage FetchXML datasets inside a `.rdl` — port of the
VSIX "Manage Datasets..." dialog), `upload` (moved from the deprecated
`devkit uploadreport`), and `download` (moved from the deprecated
`devkit downloadreport`). Each type owns a strict option set — an option
outside the set fails validation before any connection is attempted.

## Syntax

```powershell
# dataset — manage FetchXML datasets in a .rdl (no --json/--profile needed)
devkit report --type dataset --file "Report1.rdl" --action list
devkit report --type dataset --file "Report1.rdl" --action add --name "Dataset2" --fetchxml-file "filter.xml" --prefilter "account=on"

# upload — profile-based deploy of a solution's .rdl files
devkit report --type upload --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"

# upload — fast deploy a single file to an existing report
devkit report --type upload --conn "..." --file "Account.rdl" --report "Revenue" --language "1033"

# upload — update an existing report directly by GUID
devkit report --type upload --conn "..." --file "Account.rdl" --reportid "11111111-1111-1111-1111-111111111111"

# upload --create — create a new unmanaged SSRS report from a local .rdl and add it to a solution
devkit report --type upload --create --conn "..." --file "Account.rdl" --report "Revenue" --language "1033" --solution "YourSolution"

# download — download a solution's reports
devkit report --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"
```

## Options

Connection options (`--conn`, `--auth`, ...) follow the shared command base —
see [CLI-Commands](CLI-Commands) and the project `.env` fallback.

| Option | Description | Example |
|---|---|---|
| `--type`, `-t` | Required. `dataset`, `upload`, or `download`. | `--type dataset` |
| `--file`, `-f` | dataset: the `.rdl` to manage. upload: fast deploy a single `.rdl`. Not valid for download. | `--file "Report1.rdl"` |
| `--action`, `-a` | dataset only: `list` (default), `validate`, `add`, `update`, `delete`. | `--action add` |
| `--name`, `-n` | dataset: dataset name. | `--name "Dataset2"` |
| `--new-name` | dataset: new dataset name (rename on update). | `--new-name "Dataset3"` |
| `--fetchxml` | dataset: FetchXML inline (use `--fetchxml` or `--fetchxml-file`, not both). | `--fetchxml "<fetch>...</fetch>"` |
| `--fetchxml-file` | dataset: path of a file containing FetchXML. | `--fetchxml-file "filter.xml"` |
| `--prefilter`, `-p` | dataset: pre-filter toggles. | `--prefilter "account=on,ctry=off"` |
| `--force` | dataset: skip confirmations (removed fields on update, references on delete). | `--force` |
| `--report`, `-r` | upload fast deploy: existing report name, filename, or GUID (or new report display name with `--create`; defaults to file name without `.rdl`). | `--report "Revenue"` |
| `--reportid` (shorthand `-rid`) | upload fast deploy: deploy `--file` straight to this report GUID — no Config.json mapping, no name search, no language filter; exclusive with `--report` and `--create`. | `--reportid "11111111-1111-1111-1111-111111111111"` |
| `--language`, `-l` | upload fast deploy / `--create`: language name (e.g. `English`) or LCID. Default: `1033` (ignored with `--reportid`). | `--language "1033"` |
| `--create` | upload: opt-in flag to create a new unmanaged SSRS report from `--file`. Validates RDL XML, rejects duplicates in the same locale, returns the created report ID, and exits non-zero on failure. | `--create` |
| `--solution`, `-s` | upload `--create`: target unmanaged solution unique or display name to add the newly created report to (verifies membership after creation). | `--solution "YourSolution"` |

### Option sets per type

| `--type` | Allowed options |
|---|---|
| `dataset` | `--file`, `--action`, `--name`, `--new-name`, `--fetchxml`, `--fetchxml-file`, `--prefilter`, `--force` |
| `upload` | `--file`, `--report`, `--reportid`, `--language`, `--create`, `--solution` |
| `download` | (none — only the shared `--json` / `--profile`) |

## JSON Configuration

### `uploadreports` section (upload without `--file`)

```json
{
  "uploadreports": [
    {
      "profile": "DEBUG",
      "solution": "YourSolution",
      "languages": [ "1033" ]
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Solution whose `.rdl` files are uploaded (from `<solution>\<language>\` folders) |
| `languages` | array | Yes | Language codes, one subfolder per language |

With `--file`, `--json`/`--profile` become optional — the single file is
deployed directly (`--report` resolves by name/filename/GUID, `--language`
resolves the language code; default `1033`).

### `downloadreports` section (download)

```json
{
  "downloadreports": [
    {
      "profile": "DEBUG",
      "solution": "YourSolution"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Solution whose reports are downloaded |

### dataset

No JSON section — dataset actions operate directly on the `--file` `.rdl`.
A backup copy of the file is saved before `add`/`update`/`delete` modify it.

## Dataset Actions

| Action | Behavior |
|---|---|
| `list` (default) | List the datasets defined in the `.rdl` with their fields and pre-filter state |
| `validate` | Validate `--fetchxml`/`--fetchxml-file` (or the dataset named by `--name`) — root entity, fields, parameters, pre-filter |
| `add` | Add a new dataset from `--fetchxml`/`--fetchxml-file` (requires `--name`) |
| `update` | Update the dataset named by `--name`; renaming with `--new-name`; removals of fields need `--force` |
| `delete` | Delete the dataset named by `--name` (references need `--force`) |

## Related Pages

- [cli-uploadreport-deprecated](cli-uploadreport-deprecated) — deprecated `devkit uploadreport` alias
- [cli-downloadreport-deprecated](cli-downloadreport-deprecated) — deprecated `devkit downloadreport` alias
- [Connection](Connection) — connection strings and auth types

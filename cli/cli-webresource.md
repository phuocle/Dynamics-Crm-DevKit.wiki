## Purpose

`devkit webresource` uploads web resources (HTML, CSS, JavaScript, images,
etc.) to Dynamics 365 / Dataverse (`--type upload`, the default), or downloads
them from a solution (`--type download`, moved from the deprecated
`devkit downloadwebresource`).

## Syntax

```powershell
# deploy from a profile
devkit webresource --conn "YourConnectionString" --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"

# fast deploy a single file
devkit webresource --file ".\webresources\account.js" --webresource "new_/account.js"

# deploy straight to a web resource id (no name lookup at all)
devkit webresource --file ".\webresources\account.js" --webresourceid "11111111-1111-1111-1111-111111111111"

# download web resources from a solution
devkit webresource --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DOWNLOAD"
```

## Options

Every command inherits the shared connection options (`--conn`, `--auth`,
`--url`, `--clientid`, `--clientsecret`, `--pacprofile`, `--username`,
`--password`, `--domain`, `--sdk-login`, `--json`, `--profile`) — see
[CLI-Commands](CLI-Commands) for the full list and the project `.env`
fallback (`DEVKIT_*` keys, CLI args win per field).

| Option | Description | Example |
|---|---|---|
| `--type`, `-t` | `upload` (default) or `download` (uses the `downloadwebresources` section). | `--type download` |
| `--file`, `-f` | Deploy a single file without requiring a profile (upload only). | `--file ".\webresources\account.js"` |
| `--webresource`, `-w` | Unique web resource name in Dataverse when using `--file` (upload only). | `--webresource "new_/account.js"` |
| `--webresourceid` (shorthand `-wid`) | Deploy `--file` straight to this web resource GUID — no Config.json mapping and no name lookup; the id must already exist (upload only, exclusive with `--webresource`). | `--webresourceid "11111111-1111-1111-1111-111111111111"` |

Validation notes (fail fast, before connecting):

- `--file`, `--webresource`, `--webresourceid` are not accepted with
  `--type download`.
- `--webresourceid` requires `--file`, and only one of `--webresource` /
  `--webresourceid` may be given.

When `--file` is deployed without a profile and without `--webresource`, the
unique name is resolved from the web resource mapping in
`DynamicsCrm.DevKit.Config.json` next to the file.

## JSON Configuration

### `webresources` section (upload)

```json
{
  "webresources": [
    {
      "profile": "DEBUG",
      "solution": "YourSolution",
      "rootfolder": "WebResources",
      "includefiles": [ "*.js", "*.html", "*.css", "*.png", "*.svg" ],
      "excludefiles": [ "*.map", "*.ts" ],
      "dependencies": []
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Target solution unique name |
| `rootfolder` | string | Yes | Source folder containing web resources (relative to the current directory) |
| `includefiles` | array | Yes | File patterns to include |
| `excludefiles` | array | Yes | File patterns to exclude |
| `dependencies` | array | No | Web resource dependency pairs used by dependency-enabled web resources |

### `downloadwebresources` section (download)

```json
{
  "downloadwebresources": [
    {
      "profile": "DOWNLOAD",
      "solution": "YourSolution"
    }
  ]
}
```

| Property | Type | Required | Description |
|---|---|---|---|
| `profile` | string | Yes | Profile identifier |
| `solution` | string | Yes | Solution whose web resources are downloaded |

## Web Resource Naming

The unique name is built from the solution publisher prefix plus the path
under `rootfolder` (`\` becomes `/`):

```
{SolutionPrefix}/{relativepath}
```

**Examples** (publisher prefix `new`, `rootfolder: "WebResources"`):

- `WebResources/scripts/account.form.js` → `new_/scripts/account.form.js`
- `WebResources/css/styles.css` → `new_/css/styles.css`

A name coming from a `DynamicsCrm.DevKit.Config.json` mapping or an explicit
`--webresource` overrides this default.

## Supported Web Resource Types

| Extension | Web Resource Type | Type Code |
|-----------|------------------|-----------|
| `.html`, `.htm` | HTML | 1 |
| `.css` | CSS | 2 |
| `.js` | JavaScript | 3 |
| `.xml` | XML | 4 |
| `.png` | PNG Image | 5 |
| `.jpg`, `.jpeg` | JPEG Image | 6 |
| `.gif` | GIF Image | 7 |
| `.xap` | Silverlight (XAP) | 8 |
| `.xsl`, `.xslt` | XSL | 9 |
| `.ico` | Icon | 10 |
| `.svg` | SVG | 11 |
| `.resx` | RESX | 12 |

## Behavior

- Only uploads changed files (compares content) — creates new or updates
  existing web resources
- Maintains folder hierarchy in web resource names
- Web resources are uploaded but NOT automatically published — publish in
  Dynamics 365 (or via `PublishXml`) to make changes visible

## Examples

### Example 1: Upload all web resources from a profile

```powershell
devkit webresource --conn "AuthType=ClientSecret;Url=https://contoso.crm.dynamics.com;ClientId=APP_ID;ClientSecret=SECRET" --json "DynamicsCrm.DevKit.Cli.json" --profile "DEBUG"
```

### Example 2: Fast deploy a single file with a Config.json mapping

```powershell
devkit webresource --conn "..." --file ".\webresources\account.js"
```

### Example 3: Download web resources from a solution

```powershell
devkit webresource --type download --conn "..." --json "DynamicsCrm.DevKit.Cli.json" --profile "DOWNLOAD"
```

## Related Pages

- [cli-downloadwebresource-deprecated](cli-downloadwebresource-deprecated) — deprecated `devkit downloadwebresource` alias
- [Connection](Connection) — connection strings and auth types
- [WebResource Project Template](WebResource-Project-Template)

`DynamicsCrm.DevKit.Cli.json` is the profile file used by the `devkit` CLI. The VSIX project and item templates generate this file so deployment, generation, download, upload, modelbuilder, and solution packager commands can run with named profiles.

The file is usually stored in the solution root. When `--json` is a relative path and the file is not found in the current directory, the CLI searches parent directories for the same file name.

## Root Sections

The current JSON model supports these root sections:

| Section | Used by | Status |
|---|---|---|
| `servers` | `devkit server` | Active |
| `webresources` | `devkit webresource` | Active |
| `generators` | `devkit generator` | Active |
| `modelbuilders` | `devkit modelbuilder` | Active |
| `solutionpackagers` | `devkit solution` | Active |
| `downloadwebresources` | `devkit webresource --type download` | Active |
| `downloadreports` | `devkit report --type download` | Active |
| `uploadreports` | `devkit report --type upload` | Active |
| `datasources` | `devkit server --type datasources` | Active |
| `customTemplates` | Named T4 templates for supported item types, including DataverseTest | Active |
| `plugins` | `devkit plugin` or `devkit server --type plugins` | Compatibility |
| `workflows` | `devkit workflow` or `devkit server --type workflows` | Compatibility |
| `dataproviders` | `devkit dataprovider` or `devkit server --type dataproviders` | Compatibility |
| `proxytypes` | `devkit proxytype` | Compatibility; use `modelbuilders` instead |

Every profile object has a `profile` value. Pass that value with `--profile`.

## `servers`

Use `servers` for server-side deployment: plugin assemblies, workflow activities, Custom APIs, custom actions, virtual table data providers, and plugin packages.

```json
{
  "servers": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "folder": "bin\\Debug",
      "includefiles": [
        "*.Plugin.*.dll",
        "*.Plugin.*.nupkg",
        "*.Workflow.*.dll",
        "*.CustomApi.*.dll",
        "*.CustomAction.*.dll",
        "*.DataProvider.*.dll"
      ],
      "excludefiles": [
        "*.Test.dll"
      ]
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `profile` | Profile name passed to `--profile`. |
| `solution` | Dataverse solution unique name used when adding or updating components. |
| `folder` | Folder searched for deployable `.dll` and `.nupkg` files. |
| `includefiles` | Include patterns. `*` matches one folder level; `**` can be used for recursive patterns. |
| `excludefiles` | Exclude patterns. |

Fast assembly-only deployment:

```powershell
devkit server --auth FromPac --pacprofile DEV --json DynamicsCrm.DevKit.Cli.json --profile DEBUG --onlyupdateassembly
```

## Compatibility Server Sections

`plugins`, `workflows`, and `dataproviders` share the same fields as `servers`. `dataproviders` also supports `datasource`.

New configurations should use `servers` unless you are preserving an existing generated script.

```json
{
  "dataproviders": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "folder": "bin\\Debug",
      "datasource": "new_externaldatasource",
      "includefiles": [ "*.DataProvider.*.dll" ],
      "excludefiles": [ "*.Test.dll" ]
    }
  ]
}
```

## `webresources`

Use `webresources` to deploy files to Dataverse web resources.

```json
{
  "webresources": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "rootfolder": "",
      "includefiles": [
        "css\\**.css",
        "entities\\*.js",
        "html\\**.html",
        "images\\**.png",
        "js\\**.js",
        "lib\\**.js",
        "resources\\*.resx"
      ],
      "excludefiles": [
        "test\\**.js"
      ],
      "dependencies": [
        {
          "webresources": [
            "new_/entities/account.js"
          ],
          "dependencies": [
            "new_/entities/account.form.js",
            "new_/entities/account.webapi.js"
          ]
        }
      ]
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `solution` | Solution unique name used when web resources are created. |
| `rootfolder` | Base folder for matching local files. Empty means current command directory. |
| `includefiles` | Local files to upload. |
| `excludefiles` | Files to skip. |
| `dependencies` | Dataverse web resource dependency mapping. |

Single-file deployment does not require a JSON profile:

```powershell
devkit webresource --auth FromPac --pacprofile DEV --file .\js\account.js --webresource new_/js/account.js
```

## `generators`

Use `generators` for generated C#, JavaScript, and TypeScript files.

```json
{
  "generators": [
    {
      "profile": "CSharp",
      "type": "CSharp",
      "rootnamespace": "Dev.Dataverse",
      "rootfolder": "Generated",
      "entities": "account,contact",
      "debug": "true",
      "version": "4.12.34.56",
      "namespace": "Dev.Dataverse"
    },
    {
      "profile": "TS-FORM",
      "type": "TsForm",
      "rootnamespace": "Dev.Dataverse",
      "rootfolder": "src",
      "entities": "folder",
      "debug": "false"
    }
  ]
}
```

Supported `type` values in code are:

* `CSharp`
* `JsForm`
* `TsForm`
* `JsWebApi`
* `TsWebApi`

Fields:

| Field | Description |
|---|---|
| `rootfolder` | Output root folder. Empty means current command directory. |
| `rootnamespace` | Namespace used by generated code. Required for C# generation. |
| `namespace` | Additional namespace field used by newer generator scenarios. |
| `entities` | `*`, `all`, `folder`, empty, or comma-separated logical names. |
| `debug` | For script generation, controls whether output should remain readable or be minified. |
| `version` | Optional version value used by generated output. |

## `modelbuilders`

Use `modelbuilders` for early-bound class generation through PAC ModelBuilder.

```json
{
  "modelbuilders": [
    {
      "profile": "ALL",
      "namespace": "Dev.Dataverse.Model",
      "output": "Generated\\Model.cs",
      "entities": "*"
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `namespace` | Namespace for generated early-bound classes. |
| `output` | Output `.cs` file. |
| `entities` | `*`, `all`, or comma-separated logical names. |

`proxytypes` has the same shape but is a compatibility section. Prefer `modelbuilders`.

## `solutionpackagers`

Use `solutionpackagers` with `devkit solution` to extract or pack solution folders through Power Platform CLI.

```json
{
  "solutionpackagers": [
    {
      "profile": "Extract-Unmanaged",
      "solution": "devkit",
      "rootfolder": "Solutions",
      "solutiontype": "Unmanaged",
      "folder": "devkit",
      "type": "Extract",
      "mapfile": ""
    },
    {
      "profile": "Pack-Managed",
      "solution": "devkit",
      "rootfolder": "Solutions",
      "solutiontype": "Managed",
      "folder": "devkit",
      "type": "Pack",
      "mapfile": ""
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `solution` | Solution unique name. |
| `rootfolder` | Base folder for solution files. Empty means current command directory. |
| `solutiontype` | `Managed`, `Unmanaged`, or `Both`. |
| `folder` | Solution folder name under `rootfolder`. |
| `type` | `Extract` or `Pack`. |
| `mapfile` | Optional map file path relative to `rootfolder`. |

## `downloadwebresources`

```json
{
  "downloadwebresources": [
    {
      "profile": "DEBUG",
      "solution": "devkit"
    }
  ]
}
```

Downloads web resources from the specified solution into the current command directory.

## `downloadreports`

```json
{
  "downloadreports": [
    {
      "profile": "DEBUG",
      "solution": "devkit"
    }
  ]
}
```

Downloads reports from the specified solution into the current command directory.

## `uploadreports`

```json
{
  "uploadreports": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "languages": [ "English" ]
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `solution` | Solution unique name used when reports are created or updated. |
| `languages` | List of report language labels to upload. The current code expects `languages`, not `language`. |

## `datasources`

Use `datasources` to create data source entities.

```json
{
  "datasources": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "displayname": "External Account",
      "pluralname": "External Accounts",
      "name": "new_externalaccount"
    }
  ]
}
```

Fields:

| Field | Description |
|---|---|
| `solution` | Solution unique name. |
| `displayname` | Singular display name. |
| `pluralname` | Plural display name. |
| `name` | Logical name. |

## Minimal Example

```json
{
  "servers": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "folder": "bin\\Debug",
      "includefiles": [ "*.Plugin.*.dll" ],
      "excludefiles": [ "*.Test.dll" ]
    }
  ],
  "webresources": [
    {
      "profile": "DEBUG",
      "solution": "devkit",
      "rootfolder": "",
      "includefiles": [ "js\\**.js", "html\\**.html" ],
      "excludefiles": [ "test\\**.js" ],
      "dependencies": []
    }
  ],
  "generators": [
    {
      "profile": "TS-FORM",
      "type": "TsForm",
      "rootnamespace": "Dev.Dataverse",
      "rootfolder": "src",
      "entities": "folder",
      "debug": "true"
    }
  ]
}
```

## DataverseTest custom templates

An entry in `customTemplates` uses `type: "DataverseTest"`, a `title`, and a DevKit-compressed T4 `body`. Save it in the nearest `DynamicsCrm.DevKit.Cli.json` at or above the output folder. Select the title in Visual Studio or pass it to the CLI as shown here.

```powershell
devkit new-item --type DataverseTest --project Contoso.DataverseTests --test-target Contoso.Server.OnUpdate --template "Team Test"
```

For a local T4 file, use `--t4 "TeamTest.tt"` in place of the named selection. [DataverseTest T4](CSharp-Dataverse-Test-Item-Template#custom-t4)

## Related Pages

* [DynamicsCrm.DevKit.Cli](DynamicsCrm.DevKit.Cli)
* [CLI Commands](CLI-Commands)
* [Connection](Connection)

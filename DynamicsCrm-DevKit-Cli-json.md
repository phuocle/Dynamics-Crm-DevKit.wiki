# DynamicsCrm.DevKit.Cli.json

**DynamicsCrm.DevKit.Cli.json** is the core of the tool **DynamicsCrm.DevKit**, with this **json** file, you can config and run all CLI commands for faster development.

These sections below explain detail what you can config

* [plugins][#plugins]
* [workflows][]
* [webresources][]
* [dataproviders][]
* [solutionpackagers][]
* [generators][]
* [downloadwebresources][]
* [downloadreports][]
* [proxytypes][]
* [visualstudio][]

# plugins
```json
{
  ...
  "plugins": [
    {
      "profile": "DEBUG",
      "folder": "bin\\Debug",
      "solution": "LuckyStar",
      "includefiles": [
        "Abc.LuckyStar.Plugin.*.dll",
        "Plugins.dll"
        "Abc.LuckyStar.CustomAction.*.dll"
      ],
      "excludefiles": [
        "*.Test.dll"
      ]
    }
  ],
  ...
}
```
* ```"profile": "DEBUG``` You can define multi profiles, but the profile should be unique name.
* ```"folder": "bin\Debug"``` The relate folder when **DynamicsCrm.DevKit.Cli** looking
* ```"solution": "LuckyStar"``` The solution name that help **DynamicsCrm.DevKit.Cli** automatic add.
* ```"includefiles": ["Abc.LuckyStar.Plugin.*.dll", "Plugins.dll", "Abc.LuckyStar.CustomAction.*.dll" ]``` Your files you want to deploy plugins, customactions
* ```"excludefiles": [ "*.Test.dll" ]``` Some files you need to be exclude
# workflows

```json
{
  ...
  "workflows": [
    {
      "profile": "DEBUG",
      "folder": "bin\\Debug",
      "solution": "???",
      "includefiles": [
        "???.Workflow.*.dll"
      ],
      "excludefiles": [
        "???.*.Test.dll"
      ]
    }
  ],
  ...
}
```

### webresources

```json
{
  ...,
  "webresources": [
    {
      "profile": "DEBUG",
      "solution": "???",
      "prefix": "???",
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
            "???_/entities/[entity].js"
          ],
          "dependencies": [
            "???_/entities/[entity].form.js",
            "???_/entities/[entity].webapi.js"
          ]
        },
        {
          "webresources": [
            "???_/entities/[entity].webapi.js"
          ],
          "dependencies": [
            "???_/lib/WebApiClient.js"
          ]
        }
      ]
    }
  ],
  ...
}
```
### dataproviders
```json
{
  ...,
  "dataproviders": [
    {
      "profile": "DEBUG",
      "folder": "bin\\Debug",
      "solution": "???",
      "includefiles": [
        "???.DataProvider.*.dll"
      ],
      "excludefiles": [
        "???.*.Test.dll"
      ]
    }
  ],  
  ...
}
```
### solutionpackagers
```json
{
  ...,
"solutionpackagers": [
    {
      "profile": "Extract-Unmanaged",
      "rootfolder": "",
      "solution": "???",
      "solutiontype": "Unmanaged",
      "folder": "???",
      "type": "Extract",
      "mapfile": ""
    },
    {
      "profile": "Extract-Managed",
      "rootfolder": "",
      "solution": "???",
      "solutiontype": "Managed",
      "folder": "???",
      "type": "Extract",
      "mapfile": ""
    },
    {
      "profile": "Pack-Unmanaged",
      "rootfolder": "",
      "solution": "???",
      "solutiontype": "Unmanaged",
      "folder": "???",
      "type": "Pack",
      "mapfile": ""
    },
    {
      "profile": "Pack-Managed",
      "rootfolder": "",
      "solution": "???",
      "solutiontype": "Managed",
      "folder": "???",
      "type": "Pack",
      "mapfile": ""
    }
  ],
  ...
}
```
### generators
```json
{
  ...,
  "generators": [
    {
      "profile": "LATEBOUND",
      "rootnamespace": "???",
      "rootfolder": "???",
      "crmversion": "365",
      "type": "CSharp"
    },
    {
      "profile": "JS-FORM",
      "rootnamespace": "???",
      "rootfolder": "???",
      "crmversion": "365",
      "type": "JsForm"
    },
    {
      "profile": "JS-WEBAPI",
      "rootnamespace": "???",
      "rootfolder": "???",
      "crmversion": "365",
      "type": "JsWebApi"
    }
  ],
  ...
}
```
### downloadwebresources
```json
{
  ...,
  "downloadwebresources": [
    {
      "profile": "DEBUG",
      "solution": "???",
      "prefix": "???"
    }
  ],
  ...
}
```
### downloadreports
```json
{
  ...,
  "downloadreports": [
    {
      "profile": "DEBUG",
      "folder": "???",
      "solution":  "???"
    }
  ],
  ...
}
```
### proxytypes
```json
{
  ...,
  "proxytypes": [
    {
      "profile": "DEBUG",
      "namespace": "???",
      "output": "GeneratedCode.cs"
    }
  ],
  ...
}
```
### visualstudio
```json
{
  ...,
  "visualstudio": {
    "connection": "???",
    "webresourceprofile": "???"
  }
  ...
}
```
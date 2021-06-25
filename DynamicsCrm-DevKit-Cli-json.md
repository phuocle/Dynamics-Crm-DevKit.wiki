**DynamicsCrm.DevKit.Cli.json** file is the core of the tool **DynamicsCrm.DevKit**, with this **json** file, you can config and run all CLI commands for faster development.

These sections below explain detail what you can config

- [servers](#servers)
- [webresources](#webresources)
- [datasources](#datasources)
- [solutionpackagers](#solutionpackagers)
- [generators](#generators)
- [downloadwebresources](#downloadwebresources)
- [downloadreports](#downloadreports)
- [proxytypes](#proxytypes)

# servers
```json
{
  "servers": [
    {
      "profile": "DEBUG",
      "folder": "bin\\Debug",
      "solution": "???",
      "includefiles": [
        "???.Plugin.*.dll",
        "???.CustomAction.*.dll",
        "???.Workflow.*.dll",
        "???.CustomApi.*.dll",
        "???.DataProvider.*.dll"
      ],
      "excludefiles": [
        "???.*.Test.dll"
      ]
    }
  ]
}
```
* ```"profile": "DEBUG"``` You can define multi profiles. This profile use to pass to ```DynamicsCrm.DevKit.Cli``` argument ```profile```. Profile should be unique name.
* ```"folder": "bin\Debug"``` The folder when **DynamicsCrm.DevKit.Cli** looking the server ```.dll``` files
* ```"solution": "???"``` The valid logical solution name that help **DynamicsCrm.DevKit.Cli** automatic add components to it.
* ```"includefiles": ["???.Plugin.*.dll", "???.CustomAction.*.dll", "???.Workflow.*.dll", "???.CustomApi.*.dll", "???.DataProvider.*.dll"]``` files you want to deploy.
* ```"excludefiles": [ "???.*.Test.dll" ]``` files to be exclude.
# webresources

```json
{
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
            "???_/entities/[entity].form.js"
          ],
          "dependencies": [
            "???_/lib/devkit.js"
          ]
        }
      ]
    }
  ]
}
```
# datasources
```json
{
  "datasources": [
    {
      "profile": "DEBUG",
      "displayname": "???",
      "pluralname": "???",
      "solution": "???",
      "name": "???"
    }
  ],
}
```
# solutionpackagers
```json
{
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
  ]
}
```
# generators
```json
{
  "generators": [
    {
      "profile": "LATEBOUND",
      "rootnamespace": "???",
      "rootfolder": "???",
      "type": "CSharp",
      "entities": "folder",
      "debug": "?"
    },
    {
      "profile": "JS-FORM",
      "rootnamespace": "???",
      "rootfolder": "???",
      "type": "JsForm",
      "entities": "folder",
      "debug": "?"
    },
    {
      "profile": "JS-WEBAPI",
      "rootnamespace": "???",
      "rootfolder": "???",
      "type": "JsWebApi",
      "entities": "folder",
      "debug": "?"
    }
  ],
}
```
# downloadwebresources
```json
{
  "downloadwebresources": [
    {
      "profile": "DEBUG",
      "solution": "???"
    }
  ],
}
```
# downloadreports
```json
{
  "downloadreports": [
    {
      "profile": "DEBUG",
      "solution": "???"
    }
  ],
}
```
# proxytypes
```json
{
  "proxytypes": [
    {
      "profile": "ALL",
      "namespace": "???",
      "output": "GeneratedCode.cs",
      "entities": ""
    }
  ]
}
```
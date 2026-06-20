# Tool Command: documentcodegenerator

## Description

Generate server-side code documentation from compiled assemblies.

## Syntax

```powershell
devkit-tool documentcodegenerator --folder ".\bin\Debug" --output ".\docs"
```

## Options

| Option | Required | Description |
|---|---|---|
| `--folder` | Yes | Folder containing compiled DLL assemblies to scan. |
| `--output` | Yes | Output folder for generated markdown files. |
| `--devops` | No | DevOps platform: `AzureDevOps`, `GitHub`, `Jira`, or `Custom`. |
| `--org` | Conditional | DevOps organization name. Required when `--devops` is specified. |
| `--project` | No | DevOps project name. |

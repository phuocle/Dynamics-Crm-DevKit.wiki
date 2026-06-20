# Tool Command: solutionlayer

## Description

Check unmanaged active solution layers in Dataverse solutions.

## Syntax

```powershell
devkit-tool solutionlayer --conn "AuthType=..." --solutions "Core,Client" --output ".\layers.md"
```

## Options

| Option | Required | Description |
|---|---|---|
| `--conn` | Yes | Dataverse connection string. |
| `--solutions` | Yes | Comma-separated solution unique names to check. |
| `--output` | No | Output file path. If omitted, output is written to the console only. |

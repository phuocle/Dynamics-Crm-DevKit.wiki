# Tool Command: documentgenerator

## Description

Generate Dataverse entity documentation as Markdown from live solution metadata.

## Syntax

```powershell
devkit-tool documentgenerator --conn "AuthType=..." --folder ".\docs" --solution "MySolution"
```

## Options

| Option | Required | Description |
|---|---|---|
| `--conn` | Yes | Dataverse connection string. |
| `--folder` | Yes | Output folder for generated markdown files. |
| `--solution` | Yes | Dataverse solution unique name. |
| `--timezone` | No | Timezone override, for example `+7`, `-6`, or `SE Asia Standard Time`. Defaults to the WhoAmI user timezone. |

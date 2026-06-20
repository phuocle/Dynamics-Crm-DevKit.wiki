# Tool Command: coveragetoxml

## Description

Convert Visual Studio `.coverage` files to XML.

## Syntax

```powershell
devkit-tool coveragetoxml --coverage ".\coverage.coverage" --xml ".\coverage.xml" --dlls "a.dll;b.dll"
```

## Options

| Option | Required | Description |
|---|---|---|
| `--coverage` | Yes | Coverage file path. |
| `--xml` | Yes | Output XML file path. |
| `--dlls` | Yes | DLL file paths separated by `;`. |

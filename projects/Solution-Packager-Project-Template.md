### Description
Dataverse solution source-control project for extracting and packing solution zip files.

## Visual Studio Display Name

`11. Solution Packager Project`

## Purpose

Use this template for ALM workflows where Dataverse solution files need to be unpacked into source control and packed again for deployment.

## Generated Files

| File | Purpose |
|---|---|
| `Extract-Both.bat` | Extracts managed and unmanaged solution zip files. |
| `Pack-Both.bat` | Packs managed and unmanaged solution folders back into zip files. |
| `mapping.xml` | Controls how solution components map to folders and files. |

## Generated Folders

| Folder | Purpose |
|---|---|
| `Managed` | Extracted managed solution components. |
| `Unmanaged` | Extracted unmanaged solution components. |
| `Original` | Original solution zip files. |

## When To Use

- Store Dataverse solution components in source control.
- Compare solution XML changes in pull requests.
- Repack solutions for release pipelines.

## Related

- [CLI solution command](cli-solution)

### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```12. C# Solution Packager Project```

![Shared-Project-Template](images/projects/12.solutionpackager.png)

### Project convention name

```[SolutionName].SolutionPackager.[Name?].csproj```

### E.g.:
```
ABC.sln -> ABC.SolutionPackager.csproj
ABC.DEF.sln -> ABC.DEF.SolutionPackager.Module1.csproj
```

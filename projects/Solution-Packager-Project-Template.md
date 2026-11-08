Dataverse solution source-control project for extracting and packing solution zip files.

## Visual Studio Display Name

`11. Solution Packager Project`

## Purpose

Use this template for ALM workflows where Dataverse solution files need to be unpacked into source control and packed again for deployment.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```11. Solution Packager Project```

![Solution Packager Project Template](images/projects/12.solutionpackager.png)

## Project convention name

```[SolutionName].SolutionPackager[.Name?]```

```
ABC.sln -> ABC.SolutionPackager
ABC.DEF.sln -> ABC.DEF.SolutionPackager.Module1
```

## Generated Files

| File | Purpose |
|---|---|
| `Extract-Both.bat` + `Extract-Both.sh` | Extract managed and unmanaged solution zip files via the DevKit CLI. |
| `Pack-Both.bat` + `Pack-Both.sh` | Pack managed and unmanaged solution folders back into zip files via the DevKit CLI. |
| `mapping.xml` | Controls how solution components map to folders and files. |
| `README.md` | Project-local notes. |

The batch scripts call `devkit solution` with the profiles configured in `DynamicsCrm.DevKit.Cli.json`, which extracts into `Managed`, `Unmanaged`, and `Original` folders for source control.

## When To Use

- Store Dataverse solution components in source control.
- Compare solution XML changes in pull requests.
- Repack solutions for release pipelines.

## Related

- [CLI solution command](cli-solution)
- [Configuration](Configuration)

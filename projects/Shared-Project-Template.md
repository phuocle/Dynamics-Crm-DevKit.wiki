Shared Dataverse code project: generated entity helpers and reusable code compiled directly into every referencing assembly.

## Visual Studio Display Name

`01. Shared Project`

## Purpose

The big advantage of a ```Shared Project``` for a ```Dynamics CRM/Dataverse``` developer: the code is ```NOT``` compiled to a separate assembly but directly inside the main assembly of your project ([Visual Studio 2015 Shared Projects and CRM Plugins Development](https://www.crmanswers.net/2015/07/visual-studio-2015-crm-plugins.html)).

This is the ```required project``` when you use ```DynamicsCrm.DevKit``` — server projects, test projects, and console projects import its `.projitems`.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```01. Shared Project```

![01](images/projects/01/01.png)

## Project convention name

```[SolutionName].Shared```

The project name is fixed to the solution name — the wizard does not allow an extra name segment.

```
ABC -> ABC.Shared
ABC.DEF -> ABC.DEF.Shared
ABC.DEF.IJK -> ABC.DEF.IJK.Shared
```

## Created shared project

![02](images/projects/01/02.png)

## Generated Files

| File | Purpose |
|---|---|
| `Shared.shproj` + `Shared.projitems` | Shared project container and item list. |
| `EntityBase.cs` | Base class for generated late-bound entity classes. |
| `PluginCore.cs` | Base plumbing for plugin classes. |
| `PluginExecutionContext7Wrapper.cs` | Execution context wrapper helpers. |
| `DocumentMethodAttribute.cs` | Attribute used to document generated methods. |
| `Date.cs` | Date/time helpers. |
| `DevKitJson.cs` | DevKit JSON configuration model. |
| `Extension.cs` | Shared extension methods. |
| `generator.bat` + `generator.sh` | Run DevKit code generation from the command line. |
| `README.md` | Project-local notes. |

The wizard also adds a `DynamicsCrm.DevKit.Cli.json` connection configuration to the solution.

## Related

- [Server Project Template](Server-Project-Template)
- [Console Project Template](Console-Project-Template)
- [C# Late Bound Class Item Template](CSharp-Late-Bound-Class-Item-Template)

.NET Framework console utility project for Dataverse operations.

## Visual Studio Display Name

`02. Console Project`

## Purpose

Console app project with a ready ```AppSettings.Service``` connection that you can use:

* Ready to run the console app with method ```CheckWhoAmI()``` to check the ```AppSettings.Service``` connection.
* Includes a ready method ```DebugPlugin()``` for local plugin/workflow debugging scenarios.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```02. Console Project```

![01](images/projects/02/01.png)

## Project convention name

```[SolutionName].Console[.Name?]```

```
ABC -> ABC.Console
ABC -> ABC.Console.BatchJobs (entered project name: BatchJobs)
ABC.DEF -> ABC.DEF.Console
ABC.DEF.IJK -> ABC.DEF.IJK.Console
```

## Created console project

### OOB Login Control Dialog project

![02](images/projects/02/02.png)

### Others connection type project

![03](images/projects/02/03.png)

### Notes

* If you use the ```OOB SDK Control Login Dialog``` connection type, the console app asks you to log in through the SDK login control every time it runs.
* With ```Other connection types```, the ```username``` and ```password``` are saved ```without encryption``` to ```App.config```, because the console app uses these values to connect to the instance.
> We ```recommend``` you use the ```ClientSecret``` connection type.
* The .NET Framework console project does **not** support the ```DeviceCode``` and ```FromPac``` connection types. Use the [Console Core Project Template](Console-Core-Project-Template) for those.

## Generated Files

| File | Purpose |
|---|---|
| `App.cs` | Main application logic, including `CheckWhoAmI()` and `DebugPlugin()`. |
| `Program.cs` | Console entry point. |
| `App.config` | Connection settings, generated from the selected connection. |
| `Lib/Helper.cs` | Dataverse helper methods. |
| `Lib/TracingServiceFake.cs` | Simple tracing service for local debugging. |
| `README.md` | Project-local notes. |

## Technology

- .NET Framework 4.6.2.
- `Microsoft.PowerPlatform.Dataverse.Client`.
- NSubstitute.
- DynamicsCrm.DevKit analyzers.
- Imports the solution's Shared project.

## Related

- [Shared Project Template](Shared-Project-Template)
- [Console Core Project Template](Console-Core-Project-Template)
- [Connection](Connection)

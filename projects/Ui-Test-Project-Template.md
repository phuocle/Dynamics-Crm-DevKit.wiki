UI automation test project for Dataverse model-driven apps.

## Visual Studio Display Name

`10. Ui Test Project`

## Purpose

Use this template for browser-based UI tests against model-driven apps. It is configured for EasyRepro, Selenium, MSTest, and project-level test settings.

## New Project location

```New Project``` > ```DynamicsCrm.DevKit``` > ```10. Ui Test Project```

![Ui Test Project Template](images/projects/08.uitest.png)

## Project convention name

```[SolutionName].[Name?].UiTest```

The wizard inserts the extra name segment before the `.UiTest` suffix.

```
ABC.sln -> ABC.UiTest
ABC.DEF.sln -> ABC.DEF.LuckyStar.UiTest
```

## Generated Files

| File | Purpose |
|---|---|
| `App.cs` | Main UI test logic and test methods. |
| `TestSettings.cs` | Browser, credential, and environment settings. |
| `{ProjectName}.runsettings` | MSTest run settings. |
| `App.config` | App configuration. |
| `README.md` | Project-local notes. |

## Technology

- EasyRepro (`Dynamics365.UIAutomation.Api`).
- Selenium WebDriver, Support, and ChromeDriver.
- MSTest 4.5.2.
- .NET Framework 4.6.2.
- DynamicsCrm.DevKit analyzers.

## Requirements

- An **OAuth** connection — this is the only connection type the UI Test wizard accepts, because EasyRepro performs browser login with username and password.
- Dataverse test environment.
- Browser driver support for the selected browser.
- Test user credentials with suitable security roles.

## Related

- [C# Ui Test Item Template](CSharp-Ui-Test-Item-Template)
- [Connection](Connection)

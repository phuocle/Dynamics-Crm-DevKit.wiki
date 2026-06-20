### Description
UI automation test project for Dataverse model-driven apps.

## Visual Studio Display Name

`10. Ui Test Project`

## Purpose

Use this template for browser-based UI tests against model-driven apps. It is configured for EasyRepro, Selenium, MSTest, and project-level test settings.

## Generated Files

| File | Purpose |
|---|---|
| `App.cs` | Main UI test logic and test methods. |
| `TestSettings.cs` | Browser, credential, and environment settings. |
| `UiTest.runsettings` | MSTest run settings. |
| `App.config` | App configuration. |

## When To Use

- Automate model-driven app form testing.
- Test user workflows, business process flows, and navigation.
- Run repeatable UI regression tests.

## Requirements

- Dataverse test environment.
- Browser driver support for the selected browser.
- Test user credentials with suitable security roles.

## Related

- [C# Ui Test Item Template](CSharp-Ui-Test-Item-Template)

### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```08. C# Ui Test Project```

![Shared-Project-Template](images/projects/08.uitest.png)

### Project convention name

```[Name?].UiTest.csproj```

### E.g.:
```
ABC.sln -> ABC.UiTest.csproj
ABC.DEF.sln -> ABC.LuckyStar.UiTest.csproj
```

# DEVKIT1020: DataProvider Must Have DataSource

## Description

This analyzer detects `[CrmPluginRegistration]` attributes that use `PluginType.DataProvider` without a valid `DataSource`. Dataverse data provider plugins require the `DataSource` value to bind the plugin to the correct virtual table data source.

## Why This Matters

A data provider registration without `DataSource` can cause:

1. **Runtime failure**: The data provider cannot resolve the source it should serve
2. **Broken virtual tables**: Retrieve, RetrieveMultiple, Create, Update, or Delete operations may fail
3. **Deployment confusion**: The plugin registration looks valid but is incomplete
4. **Harder troubleshooting**: The issue appears at runtime instead of during development

## Detection

The analyzer flags `[CrmPluginRegistration]` attributes where:

- The registration uses `PluginType.DataProvider`
- The named `DataSource` argument is missing
- Or the named `DataSource` argument is an empty string

The analyzer supports both positional and named `PluginType` arguments.

## Code Examples

### ❌ Bad Code

```csharp
// ❌ Missing DataSource
[CrmPluginRegistration(
    "Dev.DevKit.Server.DataProviders.Cds.Retrieve",
    "Retrieve",
    PluginType.DataProvider)]
public class Retrieve : IPlugin
{
    public void Execute(IServiceProvider serviceProvider) { }
}

// ❌ Empty DataSource
[CrmPluginRegistration(
    "Dev.DevKit.Server.DataProviders.Cds.RetrieveMultiple",
    "RetrieveMultiple",
    PluginType.DataProvider,
    DataSource = "")]
public class RetrieveMultiple : IPlugin
{
    public void Execute(IServiceProvider serviceProvider) { }
}
```

### ✅ Good Code

```csharp
// ✅ DataSource is specified
[CrmPluginRegistration(
    "Dev.DevKit.Server.DataProviders.Cds.Retrieve",
    "Retrieve",
    PluginType.DataProvider,
    DataSource = "devkit_external_datasource")]
public class Retrieve : IPlugin
{
    public void Execute(IServiceProvider serviceProvider) { }
}

// ✅ Named PluginType is also supported
[CrmPluginRegistration(
    "Dev.DevKit.Server.DataProviders.Cds.Update",
    "Update",
    PluginType = PluginType.DataProvider,
    DataSource = "devkit_external_datasource")]
public class Update : IPlugin
{
    public void Execute(IServiceProvider serviceProvider) { }
}
```

## How to Fix

1. Identify the data source unique name used by the virtual table provider
2. Add `DataSource = "your_data_source_name"` to the `CrmPluginRegistration`
3. Ensure every data provider operation class uses the expected data source

### Before and After

```diff
 [CrmPluginRegistration(
     "Dev.DevKit.Server.DataProviders.Cds.Retrieve",
     "Retrieve",
-    PluginType.DataProvider)]
+    PluginType.DataProvider,
+    DataSource = "devkit_external_datasource")]
```

## Suppression

This rule should generally not be suppressed because the registration is incomplete and can fail at runtime.

```csharp
#pragma warning disable DEVKIT1020
[CrmPluginRegistration("Provider.Retrieve", "Retrieve", PluginType.DataProvider)]
#pragma warning restore DEVKIT1020
```

Or in `.editorconfig`:

```ini
[*.cs]
dotnet_diagnostic.DEVKIT1020.severity = none
```

## Related Rules

- [DEVKIT1003](DEVKIT1003.md) - Plugin image validation
- [DEVKIT1012](DEVKIT1012.md) - Consider using ITracingService in plug-ins

---

## Rule Properties

| Property | Value |
|----------|-------|
| **Rule ID** | DEVKIT1020 |
| **Category** | DynamicsCrm.DevKit |
| **Severity** | Error |
| **Enabled by default** | Yes |


# DEVKIT1019: Consider Checking context.Depth to Prevent Infinite Loops

## Description

This analyzer recommends checking `IPluginExecutionContext.Depth` in Dataverse plugin classes. Plugins can trigger themselves recursively when they update the same table or related records that fire the same registration pipeline again.

## Why This Matters

Missing a depth check can cause:

1. **Recursive execution**: A plugin update can trigger the same plugin again
2. **Infinite loops**: Recursion can continue until Dataverse stops the operation
3. **Poor user experience**: Users may see slow saves, timeouts, or generic platform errors
4. **Difficult troubleshooting**: Recursive plugin execution can create noisy trace logs and repeated system jobs

## Detection

The analyzer flags classes that:

- Implement `Microsoft.Xrm.Sdk.IPlugin`
- Contain an `Execute` method
- Do not reference a `.Depth` property anywhere in the `Execute` method body

> The analyzer checks for a `.Depth` member access. It does not require a specific threshold, but the recommended pattern is usually `if (context.Depth > 1) return;`.

## Code Examples

### ❌ Bad Code

```csharp
public class AccountUpdatePlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        var context = (IPluginExecutionContext)serviceProvider
            .GetService(typeof(IPluginExecutionContext));

        var factory = (IOrganizationServiceFactory)serviceProvider
            .GetService(typeof(IOrganizationServiceFactory));
        var service = factory.CreateOrganizationService(context.UserId);

        var target = (Entity)context.InputParameters["Target"];

        // ❌ This update can trigger the same plugin again
        var account = new Entity("account", target.Id);
        account["description"] = "Updated by plugin";
        service.Update(account);
    }
}
```

### ✅ Good Code

```csharp
public class AccountUpdatePlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        var context = (IPluginExecutionContext)serviceProvider
            .GetService(typeof(IPluginExecutionContext));

        // ✅ Prevent recursive execution
        if (context.Depth > 1)
            return;

        var factory = (IOrganizationServiceFactory)serviceProvider
            .GetService(typeof(IOrganizationServiceFactory));
        var service = factory.CreateOrganizationService(context.UserId);

        var target = (Entity)context.InputParameters["Target"];

        var account = new Entity("account", target.Id);
        account["description"] = "Updated by plugin";
        service.Update(account);
    }
}
```

## How to Fix

1. Get `IPluginExecutionContext` from the service provider
2. Check `context.Depth` early in `Execute`
3. Return before performing writes that may trigger the same plugin again
4. Keep the threshold intentional for the scenario

### Before and After

```diff
  var context = (IPluginExecutionContext)serviceProvider
      .GetService(typeof(IPluginExecutionContext));

+ if (context.Depth > 1)
+     return;
+
  // plugin logic
```

## Suppression

Suppress only when recursion is intentionally controlled by another mechanism, such as strict filtering attributes, shared variables, or a single non-recursive operation.

```csharp
#pragma warning disable DEVKIT1019
public class AccountPlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // Intentional: this plugin never writes to records that can retrigger it.
    }
}
#pragma warning restore DEVKIT1019
```

Or in `.editorconfig`:

```ini
[*.cs]
dotnet_diagnostic.DEVKIT1019.severity = none
```

## Related Rules

- [DEVKIT1001](DEVKIT1001.md) - Create/Update message should have filtering attributes
- [DEVKIT1012](DEVKIT1012.md) - Consider using ITracingService in plug-ins

---

## Rule Properties

| Property | Value |
|----------|-------|
| **Rule ID** | DEVKIT1019 |
| **Category** | DynamicsCrm.DevKit |
| **Severity** | Warning |
| **Enabled by default** | Yes |


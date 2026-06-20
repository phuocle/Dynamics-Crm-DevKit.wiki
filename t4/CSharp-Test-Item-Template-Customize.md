# C# Test T4 Customize

Use this page when customizing the T4 template behind [C# Test Class](CSharp-Test-Item-Template). The default template is `Test.tt`.

## When To Customize

Customize the test template when generated tests should include a team-specific base test class, arrange/act/assert layout, fake service setup, plugin guard assertions, test data builders, or naming conventions.

## Available Context

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for the generated test class. |
| `Context.Class` | Base test class name. The default template generates `<Class>Test`. |
| `Context.ClassWithOrder` | Available naming helper when a custom test template needs order-aware class names. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.TestTargetFullClassName` | Selected plugin or handler class under test. |
| `Context.HasTestTarget` | True when a target class was selected. |
| `Context.PluginMessage` | Message from the selected target, when available. |
| `Context.PluginStage` | Stage from the selected target, when available. |
| `Context.PluginExecution` | Execution mode from the selected target, when available. |
| `Context.PluginLogicalName` | Entity logical name from the selected target, when available. |
| `Context.HasPluginTestGuardContext` | True when enough metadata exists to generate plugin guard checks. |

## Example

```csharp
namespace <#=Context.PluginNameSpace#>
{
    public class <#=Context.ClassWithOrder#>
    {
<#if (Context.HasTestTarget) {#>
        // Target: <#=Context.TestTargetFullClassName#>
<#}#>

<#if (Context.HasPluginTestGuardContext) {#>
        // Message: <#=Context.PluginMessage#>, Stage: <#=Context.StageNumber#>
<#}#>
    }
}
```

Use [Review T4 Output](Review-Item-Template-Customize) to verify target-specific generated code.

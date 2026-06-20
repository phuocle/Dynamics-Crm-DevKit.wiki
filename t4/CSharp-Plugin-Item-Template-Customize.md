# C# Plugin T4 Customize

Use this page when customizing the T4 template behind [C# Plugin Class](CSharp-Plugin-Item-Template). The default template is `Plugin.tt`.

## When To Customize

Customize the plugin template when your team wants generated plugins to include a standard base class, tracing wrapper, guard clauses, image handling, telemetry, service helper calls, or a consistent registration comment style.

## Available Context

Plugin templates can use the full plugin context:

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for the generated plugin class. |
| `Context.Class` | Base class name selected in the wizard. |
| `Context.ClassWithOrder` | Class name with order suffix when order is not `1`. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.PluginMessage` | Selected Dataverse message. |
| `Context.PluginLogicalName` | Selected entity logical name. |
| `Context.PluginSchemaName` | Selected entity schema name. |
| `Context.PluginStage` | Selected stage. |
| `Context.StageNumber` | Dataverse stage number. |
| `Context.PluginExecution` | Synchronous or Asynchronous. |
| `Context.PluginOrder` | Step order selected in the wizard. |
| `Context.PluginComment` | Generated registration comment. |
| `Context.HasPreImage` | True when the message supports pre image. |
| `Context.HasPostImage` | True when the message and stage support post image. |

## Example

```csharp
namespace <#=Context.PluginNameSpace#>
{
    public class <#=Context.ClassWithOrder#> : IPlugin
    {
        public void Execute(IServiceProvider serviceProvider)
        {
            var context = (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));

<#if (Context.IsUpdateMessage && Context.HasPreImage) {#>
            var preImage = context.PreEntityImages.Contains("PreImage")
                ? context.PreEntityImages["PreImage"]
                : null;
<#}#>
        }
    }
}
```

Use [Review T4 Output](Review-Item-Template-Customize) before saving a template as default.


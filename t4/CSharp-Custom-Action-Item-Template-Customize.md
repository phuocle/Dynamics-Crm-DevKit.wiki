# C# Custom Action T4 Customize

Use this page when customizing the T4 template behind [C# Custom Action Class](CSharp-Custom-Action-Item-Template). The default template is `CustomAction.tt`.

## When To Customize

Customize this template when generated custom action handlers should include a standard request parser, response writer, validation block, tracing pattern, or shared service wrapper.

## Available Context

Custom action templates use plugin-style metadata:

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for the generated class. |
| `Context.ClassWithOrder` | Generated class name. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.PluginMessage` | Message selected in the wizard. |
| `Context.PluginLogicalName` | Bound entity logical name, when applicable. |
| `Context.PluginStage` | Selected stage. |
| `Context.PluginExecution` | Synchronous or Asynchronous. |
| `Context.PluginOrder` | Step order. |
| `Context.PluginComment` | Generated registration comment. |

## Example

```csharp
namespace <#=Context.PluginNameSpace#>
{
    public class <#=Context.ClassWithOrder#> : IPlugin
    {
        public void Execute(IServiceProvider serviceProvider)
        {
            var context = (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));
            var tracing = (ITracingService)serviceProvider.GetService(typeof(ITracingService));

            tracing.Trace("<#=Context.PluginMessage#> action started.");
        }
    }
}
```

Use [Review T4 Output](Review-Item-Template-Customize) before making a custom action template the default.


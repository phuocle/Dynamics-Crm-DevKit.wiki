# C# Custom API T4 Customize

Use this page when customizing the T4 template behind [C# Custom API Class](CSharp-Custom-Api-Item-Template). The default template is `CustomApi.tt`.

## When To Customize

Customize this template when generated Custom API handlers should include a standard input validation layer, output parameter helper, security check, tracing format, or shared command handler pattern.

## Available Context

Custom API templates use plugin-style metadata:

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for the generated class. |
| `Context.ClassWithOrder` | Generated class name. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.PluginMessage` | Custom API message name. |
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

            if (!context.InputParameters.Contains("Target"))
                throw new InvalidPluginExecutionException("Missing Target parameter.");
        }
    }
}
```

Use [Review T4 Output](Review-Item-Template-Customize) to inspect the generated handler.


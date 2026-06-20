# C# Workflow T4 Customize

Use this page when customizing the T4 template behind [C# Workflow Class](CSharp-Workflow-Item-Template). The default template is `Workflow.tt`.

## When To Customize

Customize the workflow template when your team wants generated workflow activities to include common input/output arguments, tracing setup, shared service helpers, naming conventions, or error handling patterns.

## Available Context

The default workflow template is intentionally simple and uses class-level context:

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for the generated workflow activity. |
| `Context.Class` | Workflow activity class name. |
| `Context.ClassWithOrder` | Class name with order suffix when order is not `1`. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.PluginOrder` | Order value from the wizard. |
| `Context.GeneratedDate` | Generation timestamp. |
| `Context.DevKitVersion` | DevKit version. |

Custom templates can also use any property available on `T4Context`, but values not collected by the workflow wizard may be empty.

## Example

```csharp
namespace <#=Context.PluginNameSpace#>
{
    public class <#=Context.ClassWithOrder#> : CodeActivity
    {
        protected override void Execute(CodeActivityContext executionContext)
        {
            var tracing = executionContext.GetExtension<ITracingService>();
            tracing.Trace("<#=Context.FullClassName#> started.");
        }
    }
}
```

Use [Review T4 Output](Review-Item-Template-Customize) to verify the generated class before saving.


# C# Data Provider T4 Customize

Use this page when customizing the T4 templates behind [C# Data Provider Class](CSharp-Data-Provider-Item-Template).

## Default Templates

The data provider item generates multiple operation files from multiple templates:

| Operation | Default template |
|---|---|
| Create | `DataProviderCreate.tt` |
| Update | `DataProviderUpdate.tt` |
| Delete | `DataProviderDelete.tt` |
| Retrieve | `DataProviderRetrieve.tt` |
| RetrieveMultiple | `DataProviderRetrieveMultiple.tt` |

## When To Customize

Customize data provider templates when every virtual table operation should use the same SDK wrapper, external API client, retry policy, mapping style, logging, or exception handling pattern.

## Available Context

| Property | Meaning |
|---|---|
| `Context.PluginNameSpace` | Namespace for generated data provider classes. |
| `Context.Class` | Base class name selected in the wizard. |
| `Context.ClassWithOrder` | Generated class name. |
| `Context.DataSource` | Data source selected in the wizard. |
| `Context.PluginSharedNameSpace` | Shared project namespace. |
| `Context.GeneratedDate` | Generation timestamp. |
| `Context.DevKitVersion` | DevKit version. |

## Example

```csharp
namespace <#=Context.PluginNameSpace#>
{
    public class <#=Context.ClassWithOrder#>
    {
        private const string DataSourceName = "<#=Context.DataSource#>";
    }
}
```

Review every generated operation after changing a data provider template because one item wizard run can create several files.


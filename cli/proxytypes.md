# CLI Task: proxytypes

> **URL**: https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/cli/proxytypes

## Overview
The `proxytypes` task generates early-bound proxy type classes using CrmSvcUtil.exe with custom extensions.

## Command Line Syntax

```cmd
DynamicsCrm.DevKit.Cli.exe /conn:"YourConnectionString" /json:"DynamicsCrm.DevKit.Cli.json" /type:proxytypes /profile:"ProfileName"
```

**OR without connection string** (using saved connection from SDK Login):

```cmd
DynamicsCrm.DevKit.Cli.exe /sdklogin:"yes" /json:"DynamicsCrm.DevKit.Cli.json" /type:proxytypes /profile:"ProfileName"
```

## Parameters

### Required Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `/json` | Path to DynamicsCrm.DevKit.Cli.json file | `"/json:DynamicsCrm.DevKit.Cli.json"` |
| `/type` | Task type (must be "proxytypes") | `"/type:proxytypes"` |
| `/profile` | Profile name from json file | `"/profile:DEFAULT"` |

### Optional Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `/conn` | Dynamics 365 connection string | `"/conn:AuthType=Office365;Url=https://yourorg.crm.dynamics.com"` |
| `/sdklogin` | Use SDK login dialog (alternative to /conn) | `"/sdklogin:yes"` |

## JSON Configuration

Add a `proxytypes` section in your `DynamicsCrm.DevKit.Cli.json`:

```json
{
  "proxytypes": [
    {
      "profile": "DEFAULT",
      "namespace": "Dev.DevKit.ProxyTypes",
      "output": "Dev.DevKit.ProxyTypes\\ProxyTypes.cs",
      "language": "CS",
   "generateGlobalOptionSets": "true",
      "generateActions": "true"
    }
  ]
}
```

### JSON Properties

| Property | Type | Required | Description | Default |
|----------|------|----------|-------------|---------|
| `profile` | string | Yes | Profile identifier | - |
| `namespace` | string | Yes | Namespace for generated classes | - |
| `output` | string | Yes | Output file path (relative to json) | - |
| `language` | string | No | Programming language: `"CS"` or `"VB"` | `"CS"` |
| `generateGlobalOptionSets` | string | No | Generate global option sets: `"true"` or `"false"` | `"true"` |
| `generateActions` | string | No | Generate custom actions: `"true"` or `"false"` | `"true"` |

## Features

### Enhanced Code Generation
Uses DynamicsCrm.DevKit.CrmSvcUtilExtensions for:
- Clean code formatting
- Improved naming conventions
- Additional metadata
- Better organization

### Supports
- **Entities**: All standard and custom entities
- **Option Sets**: Local and global option sets
- **Actions**: Custom actions and workflow messages
- **Relationships**: 1:N, N:1, N:N relationships

### Output Format
Generates a single `.cs` or `.vb` file containing:
- Entity classes with properties
- Option set enumerations
- Relationship properties
- Action request/response classes

## Examples

### Example 1: Generate C# Proxy Types
```cmd
DynamicsCrm.DevKit.Cli.exe ^
  /conn:"AuthType=Office365;Url=https://contoso.crm.dynamics.com;Username=admin@contoso.com;Password=pass" ^
  /json:"DynamicsCrm.DevKit.Cli.json" ^
  /type:proxytypes ^
  /profile:"DEFAULT"
```

**JSON**:
```json
{
  "proxytypes": [
    {
      "profile": "DEFAULT",
      "namespace": "MyProject.ProxyTypes",
 "output": "Shared\\ProxyTypes.cs",
      "language": "CS",
      "generateGlobalOptionSets": "true",
"generateActions": "true"
    }
  ]
}
```

### Example 2: Generate Using SDK Login (No Connection String)
```cmd
DynamicsCrm.DevKit.Cli.exe ^
  /sdklogin:"yes" ^
  /json:"DynamicsCrm.DevKit.Cli.json" ^
  /type:proxytypes ^
  /profile:"DEFAULT"
```

**Workflow**:
1. Opens login dialog
2. Saves connection for current session
3. Generates proxy types
4. Connection is cached for subsequent uses

### Example 3: Generate VB.NET Proxy Types
```json
{
  "proxytypes": [
    {
  "profile": "VBNET",
      "namespace": "MyProject.ProxyTypes",
      "output": "Shared\\ProxyTypes.vb",
      "language": "VB",
      "generateGlobalOptionSets": "true",
      "generateActions": "true"
    }
  ]
}
```

### Example 4: Generate Without Global Option Sets
```json
{
  "proxytypes": [
    {
    "profile": "MINIMAL",
      "namespace": "MyProject.Entities",
   "output": "Entities\\EarlyBound.cs",
      "language": "CS",
      "generateGlobalOptionSets": "false",
      "generateActions": "false"
    }
  ]
}
```

## Generated Code Structure

### Entity Class Example
```csharp
namespace Dev.DevKit.ProxyTypes
{
    [EntityLogicalName("account")]
    public partial class Account : Entity
    {
        public static class Fields
        {
     public const string AccountId = "accountid";
          public const string Name = "name";
            public const string PrimaryContactId = "primarycontactid";
        }

        public Guid AccountId
        {
 get { return GetAttributeValue<Guid>("accountid"); }
            set { SetAttributeValue("accountid", value); }
        }

      public string Name
      {
    get { return GetAttributeValue<string>("name"); }
       set { SetAttributeValue("name", value); }
        }

        public EntityReference PrimaryContactId
     {
            get { return GetAttributeValue<EntityReference>("primarycontactid"); }
        set { SetAttributeValue("primarycontactid", value); }
        }
    }
}
```

### Option Set Example
```csharp
public enum Account_StatusCode
{
    Active = 1,
    Inactive = 2
}
```

### Custom Action Example
```csharp
[RequestProxy(typeof(new_CustomActionRequest))]
[ResponseProxy(typeof(new_CustomActionResponse))]
public class new_CustomAction
{
    // Request and Response properties
}
```

## Output

Sample output:
```
|
| ? Generating proxy types...
| ? Connected to: https://contoso.crm.dynamics.com
| ? Output: Dev.DevKit.ProxyTypes\ProxyTypes.cs
| ?? Entities: 150
| ?? Global Option Sets: 50
| ?? Actions: 10
| ? Generation completed successfully
|
```

## CrmSvcUtil Extensions

The task uses `DynamicsCrm.DevKit.CrmSvcUtilExtensions.dll` which provides:

### Code Generation Services
- **INamingService**: Improved naming conventions
- **ICodeWriterFilterService**: Enhanced entity/attribute filtering
- **ICodeGenerationService**: Better code organization
- **ICustomizeCodeDomService**: Custom code DOM modifications

### Benefits
- Cleaner generated code
- Better IntelliSense
- Consistent naming
- Additional metadata attributes

## Common Issues

### Issue: CrmSvcUtil.exe not found
**Solution**: Ensure Microsoft.CrmSdk.XrmTooling.CrmConnector.PowerShell is installed via NuGet

### Issue: Connection timeout during generation
**Solution**: Large metadata may take time. Be patient or filter entities if possible

### Issue: Permission denied
**Solution**: Ensure user has privileges to read entity metadata

### Issue: File in use error
**Solution**: Close Visual Studio or any process using the output file

## Performance Tips

1. **Use specific entity lists** if possible (requires custom filtering)
2. **Generate during off-peak hours** for large organizations
3. **Disable unused options** (global option sets, actions) if not needed
4. **Use `/sdklogin`** to avoid typing connection strings repeatedly

## Best Practices

1. **Version control** the generated file
2. **Don't manually edit** the generated code (use partial classes)
3. **Regenerate periodically** to stay in sync with metadata changes
4. **Use partial classes** for custom logic

### Using Partial Classes
```csharp
// In a separate file: Account.Custom.cs
namespace Dev.DevKit.ProxyTypes
{
    public partial class Account
    {
        // Your custom properties and methods
        public string FullAddress
 {
 get { return $"{Address1_Line1}, {Address1_City}"; }
        }
 }
}
```

## CI/CD Integration

### Azure DevOps Pipeline Example
```yaml
- task: PowerShell@2
  displayName: 'Generate Proxy Types'
  inputs:
    targetType: 'inline'
    script: |
  .\DynamicsCrm.DevKit.Cli.exe `
        /conn:"$(ConnectionString)" `
        /json:"DynamicsCrm.DevKit.Cli.json" `
        /type:proxytypes `
  /profile:"DEFAULT"
```

### GitHub Actions Example
```yaml
- name: Generate Proxy Types
  run: |
    .\DynamicsCrm.DevKit.Cli.exe `
      /conn:"${{ secrets.D365_CONNECTION }}" `
      /json:"DynamicsCrm.DevKit.Cli.json" `
      /type:proxytypes `
      /profile:"DEFAULT"
```

## Related Tasks
- [generators](generators) - Generate late-bound classes (alternative approach)

## See Also
- [DynamicsCrm.DevKit.Cli](../DynamicsCrm.DevKit.Cli)
- [Connection Strings](../Connection)
- [ProxyTypes Project Template](../ProxyTypes-Project-Template)

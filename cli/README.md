# CLI Tasks Index

> **Main Documentation**: [DynamicsCrm.DevKit.Cli](../DynamicsCrm.DevKit.Cli)

## All Available Tasks

### ?? Server-Side Development
Deploy and register server-side components (Plugins, Workflows, Custom Actions, Custom APIs, Data Providers)

- **[server](server)** - Universal server component deployment
- **[plugins](plugins)** - Plugin assembly deployment  
- **[workflows](workflows)** - Workflow activity deployment
- **[dataproviders](dataproviders)** - Virtual entity data provider deployment

### ?? Code Generation  
Generate code from Dynamics 365 / Dataverse metadata

- **[generators](generators)** - Generate C# late-bound classes, TypeScript forms, or WebAPI clients
- **[proxytypes](proxytypes)** - Generate C# early-bound proxy types using CrmSvcUtil

### ?? Web Resources
Manage web resources (JavaScript, CSS, HTML, Images, etc.)

- **[webresources](webresources)** - Upload web resources to Dynamics 365
- **[downloadwebresources](downloadwebresources)** - Download web resources from Dynamics 365

### ?? Solutions
Solution packaging and deployment

- **[solutionpackagers](solutionpackagers)** - Pack and unpack Dynamics 365 solutions

### ?? Reports
SSRS report management

- **[downloadreports](downloadreports)** - Download reports from Dynamics 365
- **[uploadreports](uploadreports)** - Upload reports to Dynamics 365

### ?? Data Sources
Virtual entity data source management

- **[datasources](datasources)** - Create and configure virtual entity data sources

## Quick Reference

| Task | Purpose | Input | Output |
|------|---------|-------|--------|
| [server](server) | Deploy server components | DLL/NUPKG files | Registered plugins/workflows |
| [generators](generators) | Generate code | Metadata | C#/TypeScript files |
| [proxytypes](proxytypes) | Generate proxy types | Metadata | ProxyTypes.cs |
| [webresources](webresources) | Upload web resources | JS/CSS/HTML/Images | Web resources in D365 |
| [solutionpackagers](solutionpackagers) | Pack/unpack solutions | Solution ZIP | Unpacked files |

## Common Workflows

### Development Workflow
1. **[generators](generators)** - Generate entity classes
2. **[server](server)** - Deploy plugins (development)
3. **[webresources](webresources)** - Upload web resources
4. Publish and test

### Deployment Workflow
1. **[solutionpackagers](solutionpackagers)** - Pack solution
2. Deploy solution ZIP to target environment
3. **[server](server)** - Deploy customizations (if needed)

### Continuous Integration
```cmd
REM Step 1: Generate latest code
DynamicsCrm.DevKit.Cli.exe /conn:"..." /json:"..." /type:generators /profile:"ALL"

REM Step 2: Build solution
msbuild YourSolution.sln /p:Configuration=Release

REM Step 3: Deploy plugins
DynamicsCrm.DevKit.Cli.exe /conn:"..." /json:"..." /type:servers /profile:"RELEASE"

REM Step 4: Deploy web resources
DynamicsCrm.DevKit.Cli.exe /conn:"..." /json:"..." /type:webresources /profile:"RELEASE"

REM Step 5: Pack solution
DynamicsCrm.DevKit.Cli.exe /conn:"..." /json:"..." /type:solutionpackagers /profile:"RELEASE" /version:"1.0.0.0"
```

## See Also
- [DynamicsCrm.DevKit.Cli - Main Documentation](../DynamicsCrm.DevKit.Cli)
- [DynamicsCrm.DevKit.Cli.json Configuration](../DynamicsCrm.DevKit.Cli.json)
- [Connection Strings](../Connection)

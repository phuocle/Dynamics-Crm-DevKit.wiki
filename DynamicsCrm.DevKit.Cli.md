# Arguments

* ```/conn``` [connection string](https://docs.microsoft.com/en-us/powerapps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect) value
* ```/sdklogin``` ?
  * ```yes``` use the ```OOB SDK Control Login```
  * ```no``` use the argument ```/conn```
* ```/json``` related file path to [DynamicsCrm.DevKit.Cli.json](DynamicsCrm.DevKit.Cli.json)
* ```/type```
  * ```webresources``` used by [WebResource Project Template](projects/WebResource-Project-Template)
  * ```solutionpackagers``` used by [Solution Packager Project Template](projects/Solution-Packager-Project-Template)
  * ```generators``` used by ```items template```
    * [CSharp Late Bound Class Item Template](items/CSharp-Late-Bound-Class-Item-Template)
    * [JavaScript Form Item Template](items/JavaScript-Form-Item-Template)
    * [JavaScript WebApi Item Template](items/JavaScript-WebApi-Item-Template)
    * [TypeScript Form Item Template](items/TypeScript-Form-Item-Template)
    * [TypeScript WebApi Item Template](items/TypeScript-WebApi-Item-Template)
    * [TypeScript Dialog Item Template](items/TypeScript-Dialog-Item-Template)
    * [JavaScript Dialog Item Template](items/JavaScript-Dialog-Item-Template)
  * ```proxytypes``` used by [ProxyTypes Project Template](projects/ProxyTypes-Project-Template)
  * ```downloadreports``` used by [Report Project Template](projects/Report-Project-Template)
  * ```datasources``` used by [CSharp Data Provider Item Template](items/CSharp-Data-Provider-Item-Template)
  * ```servers``` used by server project and server-side item templates
    * [Server Project Template](projects/Server-Project-Template)
    * [CSharp Plugin Item Template](items/CSharp-Plugin-Item-Template)
    * [CSharp Workflow Item Template](items/CSharp-Workflow-Item-Template)
    * [CSharp Custom Action Item Template](items/CSharp-Custom-Action-Item-Template)
    * [CSharp Custom Api Item Template](items/CSharp-Custom-Api-Item-Template)
    * [CSharp Data Provider Item Template](items/CSharp-Data-Provider-Item-Template)
* ```/profile``` support multi profiles, you need specify a valid profile together with the argument ```/type```
* ```/version``` used by [Solution Packager Project Template](projects/Solution-Packager-Project-Template)
* ```/onlyupdateassembly```
  * ```yes``` when ```/type:"servers"```, use this argument for fast deploy because it only ```update``` the assembly file to ```connected``` instance.
  * ```no``` default value. Full deploy.

# Examples

## Fast deploy server projects with profile DEBUG use OOB control login
```bat
DynamicsCrm.DevKit.Cli.exe /sdklogin:"yes" /json:"..\DynamicsCrm.DevKit.Cli.json" /type:"servers" /profile:"DEBUG" /onlyupdateassembly:"yes"
```

## Deploy server projects with profile DEBUG use ClientSecret
```bat
DynamicsCrm.DevKit.Cli.exe /conn:"AuthType=ClientSecret;Url=https://dev-devkit.crm5.dynamics.com;ClientId=e31fc7d6-4dce-46e3-8677-04ab0a2968e3;ClientSecret=?-iwRSB0te8o]pHX_yVQLJnUqziB1E0h;" /json:"..\DynamicsCrm.DevKit.Cli.json" /type:"servers" /profile:"DEBUG"
```

## Deploy server projects with profile DEBUG use OAuth (password encrypted)
```bat
DynamicsCrm.DevKit.Cli.exe /conn:"AuthType=OAuth;Url=https://dev-devkit.crm5.dynamics.com/main.aspx;Username=dev@pldevkit.onmicrosoft.com;Password=rnUm+mwAfLTUOsiKuF8Nz/VMtJ2s3tH4ND1JyenFWKQ=;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=app://58145B91-0C36-4500-8554-080854F2AC97;LoginPrompt=Auto" /json:"..\DynamicsCrm.DevKit.Cli.json" /type:"servers" /profile:"DEBUG"
```

## Deploy server projects with profile DEBUG use OAuth (password **not** encrypted)
```bat
DynamicsCrm.DevKit.Cli.exe /conn:"AuthType=OAuth;Url=https://dev-devkit.crm5.dynamics.com/main.aspx;Username=dev@pldevkit.onmicrosoft.com;Password=!DynamicsD3vKit7;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=app://58145B91-0C36-4500-8554-080854F2AC97;LoginPrompt=Auto" /json:"..\DynamicsCrm.DevKit.Cli.json" /type:"servers" /profile:"DEBUG"
```

## Deploy server projects with profile DEBUG use AD (password **not** encrypted)
```bat
DynamicsCrm.DevKit.Cli.exe /conn:"AuthType=AD;Url=http://localhost/CRM;Domain=crm;Username=crmadmin;Password=p@ssw0rd01;" /json:"..\DynamicsCrm.DevKit.Cli.json" /type:"servers" /profile:"DEBUG"
```

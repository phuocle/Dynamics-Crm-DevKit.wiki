
# Arguments

* ```/conn``` [connection string](https://docs.microsoft.com/en-us/powerapps/developer/data-platform/xrm-tooling/use-connection-strings-xrm-tooling-connect) value
* ```/sdklogin```
  * ```yes``` use the OOB control login
  * ```no``` use the argument ```/conn```
* ```/json``` related file path to [DynamicsCrm.DevKit.Cli.json](DynamicsCrm.DevKit.Cli.json)
* ```/type```
  * ```webresources``` used by [WebResource Project Template](WebResource-Project-Template)
  * ```solutionpackagers``` used by [Solution Packager Project Template](Solution-Packager-Project-Template)
  * ```generators``` used by **items template**
    * [CSharp Late Bound Class Item Template](CSharp-Late-Bound-Class-Item-Template)
    * [JavaScript Form Item Template](JavaScript-Form-Item-Template)
    * [JavaScript WebApi Item Template](JavaScript-WebApi-Item-Template)
  * ```proxytypes``` used by [ProxyTypes Project Template](ProxyTypes-Project-Template)
  * ```downloadwebresources``` used by [Download WebResources Item Template](Download-WebResources-Item-Template)
  * ```downloadreports``` used by [Report Project Template](Report-Project-Template)
  * ```datasources``` used by [Data Provider Project Template](Data-Provider-Project-Template)
  * ```servers``` used by **projects template**
    * [Server Project Template](Server-Project-Template)
    * [Plugin Project Template](Plugin-Project-Template)
    * [Workflow Project Template](Workflow-Project-Template)
    * [Custom Action Project Template](Custom-Action-Project-Template)
    * [Custom Api Project Template](Custom-Api-Project-Template)
    * [Data Provider Project Template](Data-Provider-Project-Template)
* ```/profile``` ```DynamicsCrm.DevKit.Cli.json``` support multi profiles, when ```DynamicsCrm.DevKit.Cli``` execute you need sepcify a valid profile for the ```/type```
* ```/version``` used by [Solution Packager Project Template](Solution-Packager-Project-Template)
* ```/onlyupdateassembly```
  * ```yes``` when ```/type:"servers"```, use this argument for fast deploy because it only **update** the assembly file to ```connected``` instance.
  * ```no``` default value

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
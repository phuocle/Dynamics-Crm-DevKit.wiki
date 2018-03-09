# Task
* DevOps
# Coding
1. Open **```Wooow.Kool```** root folder by **```Window Explorer```**. Then create a **```DevOps.bat```** here
```bat
@echo off
for /f "delims=" %%d in ('dir /a:d /o:-n /s packages\PL.DynamicsCrm.DevKit.Cli.* /b') do (
    set PLDynamicsCrmDevKitCli=%%d
    goto break
)
:break
set CrmConnection="AuthType=Office365;Url=https://xxx.crm.dynamics.com;Username=admin@xxx.onmicrosoft.com;Password=xxx;"
"%PLDynamicsCrmDevKitCli%\tools\PL.DynamicsCrm.DevKit.Cli.exe" /conn:%CrmConnection% /json:"PL.DynamicsCrm.DevKit.Cli.json" /type:"" /profile:"RELEASE" /version:"1.0.0.0"
exit
```
**NOTED** Remember change your **```Url```**, **```Username```**, **```Password```**

2. Open file **```PL.DynamicsCrm.DevKit.Cli.json```** by Notepad and edit these information in section: **```RELEASE```**
    * ```plugins```
      * ```plugins.solution: "Kool",```
      * ```plugins.includefiles: [ "Wooow.*.dll" ],```
    * ```workflows```
      * ```workflows.solution: "Kool",```
      * ```workflows.includefiles: [ "Wooow.*.dll" ],```
    * ```webresources```
      * ```webresources.solution: "Kool",```
      * ```webresources.prefix: "wo_",```
      * ```webresources.rootfolder: "Wooow.Kool.WebResource",```
      * ```webresources.dependencies.dependencies: [ "wo_/lib/require.js" ],```
3. Rebuild solution to **```Release```** mode.
4. Run **```DevOps.bat```** to deploy Dynamics Crm
5. Check-in all files to your source control.
6. You finished this tutorial.
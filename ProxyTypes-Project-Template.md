### Description
**Which is the big advantage of Shared Projects for a Dynamics CRM developer?**
> With Shared Projects the code is NOT compiled to a separate assembly but directly inside the main assembly of your project.
* [Visual Studio 2015 Shared Projects and CRM Plugins Development](https://www.crmanswers.net/2015/07/visual-studio-2015-crm-plugins.html)
### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```09. C# ProxyTypes Project```

![Shared-Project-Template](images/projects/09.proxytypes.png)

### Project convention name
```[SolutionName].ProxyTypes.csproj```
### E.g.:
```
ABC.sln -> ABC.ProxyTypes.csproj
ABC.DEF.sln -> ABC.DEF.ProxyTypes.csproj
ABC.DEF.IJK.sln -> ABC.DEF.IJK.ProxyTypes.csproj
```
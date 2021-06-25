### Description
**Which is the big advantage of Shared Projects for a Dynamics CRM developer?**
> With Shared Projects the code is NOT compiled to a separate assembly but directly inside the main assembly of your project.
([Visual Studio 2015 Shared Projects and CRM Plugins Development](https://www.crmanswers.net/2015/07/visual-studio-2015-crm-plugins.html))

>This is **required project** if you want working with **DynamicsCrm.DevKit**
### New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > **```01. Shared Project```**

![01](images/projects/01/01.png)

### Project convention name
```[SolutionName].Shared```
### E.g. for with solution name:
```
ABC -> AB.Shared
ABC.DEF -> ABC.DEF.Shared
ABC.DEF.IJK -> ABC.DEF.IJK.Shared
```
### Created shared project
![02](images/projects/01/02.png)
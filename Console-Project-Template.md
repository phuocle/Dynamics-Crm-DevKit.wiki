## Description
Help you create a console project, and ready to run the console app with request ```WhoAmIRequest```

### Notes
* If you use ```OOB Control Login``` type, every time the console app run it ask you login to the dynamics instance by ```OOB Control Login```
* ```Others connection``` type saved **username**, **password without encrypt** to ```app.config```. When the console app run, it use these values to connect to dynamics instance. (You can be use this type the batch job app)

## New Project location
```New Project``` > ```DynamicsCrm.DevKit``` > ```02. Console Project```

![01](images/projects/02/01.png)

## Project convention name

```[SolutionName].Console.[Name?]```

## E.g.:
```
ABC -> ACB.Console
ABC -> ABC.Console.BatchJobs (entered project name: BatchJobs)
ABC.DEF -> ABC.DEF.Console
ABC.DEF.IJK.sln -> ABC.DEF.IJK.Console
```

## Created console project
### OOB Login Control type project
![02](images/projects/02/02.png)

### Others connection type project
![03](images/projects/02/03.png)

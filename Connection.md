# Connection

```DynamicsCrm.DevKit``` support ```4``` connection types
1. ```AD```
2. ```ClientSecret```
3. ```OAuth```
4. ```OOB SDK Control Login```

![01](images/connection/01.png)
> ```DynamicsCrm.DevKit``` Connections Dialog
## Notes

* ```AD```, ```ClientSecrect```, ```OAuth``` connection types saved your ```connection string``` to file **[DynamicsCrm.DevKit.json](DynamicsCrm-DevKit-json)** in the ```root folder``` of your ```visual studion solution```. It can re-use later when you open this dialog with the ```Saved Connections``` dropdown.
* With ```AD``` and ```OAuth``` connection types, ```password will encrypted``` before saved to file. Please note, ```decrypt method``` also included in this project, so anybody with a small skill can know the decrypt method in the project and use it to decrypt your password. We ```recommend``` you use your ```temporary password``` if you want use these connection types.
* ```ClientSecrect``` saved the ```Client Id``` and ```Secret Key``` to file ```without encrypt```.
* ```OOB SDK Control Login``` when use, it ```don't save your password``` to file. We ```recommend``` you use this connection type.

![02](images/connection/02.png)
>```DynamicsCrm.DevKit``` OOB SDK Control Login Dialog
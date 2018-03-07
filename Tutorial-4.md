# Task
* ~~Account Name always uppercase and~~ don't allow user edit it. 
# Coding
1. Add PL.DynamicsCrm.DevKit > [17. C# WebResource Project](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/WebResource-Project-Template) to solution. 
    * A popup form opened.
    * Select saved connection or create new connection.
    * Click **```OK```**
    * PL.DynamicsCrm.DevKit created webresource project name: **```Wooow.Kool.WebResource```**
2. Add PL.DynamicsCrm.DevKit > [05. JavaScript require.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Require-Item-Template) to **```lib```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```require.js```** file in **```lib```** folder.
    * Open **```require.js```** file, edit **```?????????????????????????????????????_/```** to **```wo_/```**
3. Add PL.DynamicsCrm.DevKit > [06. JavaScript WebApiClient.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-WebApi-Client-Item-Template) to **```lib```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```WebApiClient.js```** file in **```lib```** folder.
4. Add PL.DynamicsCrm.DevKit > [03. JavaScript FormBase.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-FormBase-Item-Template) to **```lib```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```FormBase.js```** and **```FormBase.debug.js```** files in **```lib```** folder.
    * **```FormBase.js```** should be use in the production server.
    * **```FormBase.debug.js```** should be use in dev/test server
5. Add PL.DynamicsCrm.DevKit > [25. JavaScript WebApiBase.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-WebApiBase-Item-Template) to **```lib```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```WebApiBase.js```** file in **```lib```** folder.
6. Add PL.DynamicsCrm.DevKit > [01. JavaScript crm.intellisense.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-Crm-Intellisense-Item-Template) to **```entities```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```crm.intellisense.js```** file in **```entities```** folder.
7. Add PL.DynamicsCrm.DevKit > [02. JavaScript webapi.intellisense.js](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-WebApi-Intellisense-Item-Template) to **```entities```** folder of **```Wooow.Kool.WebResource```** project.
    * PL.DynamicsCrm.DevKit created **```webapi.intellisense.js```** file in **```entities```** folder.
8. Add PL.DynamicsCrm.DevKit > [07. JavaScript WebApi](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/JavaScript-WebApi-Item-Template) to **```entities```** folder of **```Wooow.Kool.WebResource```** project.
    * A popup form opened.
    * Select saved connection or create new connection.
      * PL.DynamicsCrm.DevKit load all entities and bind to dropdown Class.
    * Select **```Account```**
    * Click **```OK```**
    * PL.DynamicsCrm.DevKit created **```5```** JavaScript files
      * **```Account.js```** write your JavaScript code here. **Deploy** this file to Dynamics Crm.
      * **```Account.form.js```** _**DON'T**_ changes this file, it will be lost when you re-generate. **Deploy** this file to Dynamics Crm.  
      * **```Account.form.intellisense.js```** _**DON'T**_ changes this file, it will be lost when you re-generate. _**DON'T**_ **deploy** this file to Dynamics Crm.
      * **```Account.webapi.js```** _**DON'T**_ changes this file, it will be lost when you re-generate. **Deploy** this file to Dynamics Crm.
      * **```Account.webapi.intellisense.js```** _**DON'T**_ changes this file, it will be lost when you re-generate. _**DON'T**_ **deploy** this file to Dynamics Crm.


Your **```Solution Explorer```** after you finished this tutorial
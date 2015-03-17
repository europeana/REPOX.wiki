###Repox available services###
- - -
Repox has services as a Repox gui, OAI Handler, REST API etc.  

1. Accessing the Repox GUI  
&nbsp;&nbsp;&nbsp;&nbsp;After the repox build is completed and the `repox-name.war` file is deployed, the Repox GUI can be accessed from the browser using the context `/repox-name`. Default username: `admin`, password: `admin` .  

2. Accessing the OAI Handler  
&nbsp;&nbsp;&nbsp;&nbsp;The OAI Handler of the OAI server embedded in Repox can be accessed with the context `/OAIHandler`  

3. Accessing the REST API  
&nbsp;&nbsp;&nbsp;&nbsp;The available REST API is accessed from the context `/repox/rest` and a valid call showing the options available is `/repox/rest/options`  

4. Accessing Embedded Swagger UI  
&nbsp;&nbsp;&nbsp;&nbsp;Repox has a customised embedded Swagger UI which is used for a fast testing tool of the Repox REST API and is available through the context `/repox/gui/index.html`  

5. Accessing the Swagger dynamic generation of JSON  
&nbsp;&nbsp;&nbsp;&nbsp;Swagger provides server integration for dynamically generate Swagger documented JSON files and can be seen at the context `/repox/rest/api-docs`. Default username: `temporary`, password: `temporary` .  

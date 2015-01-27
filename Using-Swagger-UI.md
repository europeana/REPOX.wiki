###Swagger UI###
- - -
Repox has a embedded a customised version of Swagger UI for REST API documentation and easy using through it's interface.  

Access the Swagger ui through the context `/repox/gui/index.html`, add you api url location in the first field which should have context `/repox/rest/api-docs` and should be something like `http://<yourhost>:<yourport>/repox/rest/api-docs`.  

This customised Swagger UI has a username and a password field so it can access the REST API calls of Repox that have Basic Authentication using Spring security and configuration of the credentials can be configured in the module `repox-server-rest-jersey` inside the `/WEB-INF/security.xml` file.  

Sample username = `temporary`  
Sample password = `temporary`



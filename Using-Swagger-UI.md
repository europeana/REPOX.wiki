###Swagger UI###
- - -
Repox has a embedded a customised version of Swagger UI for REST API documentation and easy using through it's interface.  

To setup the Swagger-UI url's you have to update the `web.xml` file located in the `repox-gui` sub-module under the `src/main/webapp/WEB-INF` directory. What you need to update before building repox is the following section:

    <servlet>
        <servlet-name>JerseyJaxrsConfig</servlet-name>
        <servlet-class>com.wordnik.swagger.jersey.config.JerseyJaxrsConfig</servlet-class>
        <init-param>
            <param-name>api.version</param-name>
            <param-value>1.0.0</param-value>
        </init-param>
        <init-param>
            <param-name>swagger.api.basepath</param-name>
            <param-value>http://localhost:8080/repox/rest</param-value>
        </init-param>
        <load-on-startup>5</load-on-startup>
    </servlet>

The `<param-value>http://localhost:8080/repox/rest</param-value>` is the url of the rest api url of your preference, which is build up of the `http://<your-server>:<your-port>/<app-name>/<rest-api-endpoint>`, the `<rest-api-endpoint>` is also defined in the same `web.xml` file. This is basically used from the Server integration that dynamically provides JSON at runtime and needs this URL to be able to access the actual rest api endpoint.

Access the Swagger ui through the context `/<app-name>/gui/index.html`, add your api url location in the first field which should have context `/<app-name>/rest/api-docs` and should be something like `http://<your-host>:<your-port>/<app-name>/rest/api-docs` and Explore.  

This customised Swagger UI has a username and a password field so it can access the REST API calls of Repox that have Basic Authentication using Spring security and configuration of the credentials can be configured in the module `repox-server-rest-jersey` inside the `/WEB-INF/security.xml` file.  

Sample username = `temporary`  
Sample password = `temporary`


**Example of the homepage:**  
![Swagger Homepage](https://github.com/europeana/REPOX/blob/master/resources/src/main/resources/swagger-ui-images/Homepage.png)

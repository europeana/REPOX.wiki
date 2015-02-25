###Repox configuration###
- - -
To deploy Repox successfully one needs to have the configuration correctly in place.  
The most important file for defining configurations is the `configuration.properties` file located in the `repox-resources` module. Second very important is the `web.xml` file located in the `repox-gui` sub-module under the path `src/main/webapp/WEB-INF`.  

There are two ways of having a configuration file:  
  
1. The first one is by updating the configuration properties of the file located in `repox-resources`.  
2. The other option is to copy the `configuration-properties` file from the `repox-resources` module in an other location and modify it accordingly. After that, when deploying Repox in a servlet container you need to declare the JVM system variable `repox.data.dir` of the directory where the required `configuration.properties` file is located, like so `repox.data.dir=/path/to/configuration/dir`. Repox then will use this configuration file and bypass the one from `repox-resources`.

Make sure that the configuration directories specified in the `configuration.properties` file are writable by the servlet container.  
Create a database to be used from repox with a database user with password and update the database configuration in the `configuration.properties` file, as well the directory paths.
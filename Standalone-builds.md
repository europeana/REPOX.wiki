###Standalone Building###
- - -
This section is to provide you with information on building standalone components of Repox. It is not recommended to use separate Repox components and it was only used for testing.

There are only two modules that can be built as standalones and these are `repox-server-oai` and `repox-server-rest-jersey`.

The process of building either one of them is:  
1. Check that the `configuration.properties` file is up to date in the `repox-resources` module  
2. Run the maven build as `process-resources -Pcopy-resources`  
3. Refresh the module if working from an IDE  
4. Build the project with `clean package`  

Then it can be deployed in a servlet container for testing.

Reminder here, if there are 2 different applications running at the same time and modifying the same files the changes from one application will not be visible to the other.
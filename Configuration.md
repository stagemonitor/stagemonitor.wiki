# Configuration
Stagemonitor allows you to use two differend ways of configuration.

## With `stagemonitor.properties`
To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application.

## With Java System Properties
As of 0.5.0, it is also possible to override any configuration setting you did in `stagemonitor.properties` with Java system properties. You can also choose to configure stagemonitor exclusively with system properties and not to have a `stagemonitor.properties` file.

See [[Defining Java System Properties]] for examples of how to define system properties on the command line, with Tomcat and JBoss.

## Environment specific configuration
If you want to configure stagemonitor differently depending on the environment, you can create a additional config file for each environment. Example:

`stagemonitor.properties`: shared configuration

`stagemonitor-dev.properties`: configuration for local development

`stagemonitor-prod.properties`: configuration for production environment

To tell stagemonitor, which environment is currently active, provide the Java system property `stagemonitor.property.overrides=stagemonitor-<env>.properties`. 
See [[Defining Java System Properties]] for examples of how to do that on the command line, with Tomcat and JBoss.

---

See [[Configuration Options]] for all available configuration parameters.
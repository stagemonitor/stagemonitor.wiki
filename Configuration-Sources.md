Stagemonitor allows you to use many different configuration sources. It is even possible to provide your own configuration sources. The in browser widget helps you to manage the configuration and the different configuration sources. It includes a configuration tab in which you can dynamically update stagemonitor's configuration and view the available configuration sources.

For each configuration option, you can view documentation, find out about the configuration source of the current value, see validation errors and save a new value to a arbitrary configuration source.

![configuration](https://cloud.githubusercontent.com/assets/2163464/12064169/713b0cbc-afbc-11e5-8ff3-ed93b2349bc4.png)

# Ordering
The order of the configuration sources is as follows:

- Transient Configuration Source
- Elasticsearch (if configured)
- Java System Properties
- stagemonitor.properties
- Environment Variables

# Properties file
To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application.

## Environment specific configuration
If you want to configure stagemonitor differently depending on the environment, you can create a additional config file for each environment. Example:

`stagemonitor.properties`: shared configuration

`stagemonitor-dev.properties`: configuration for local development

`stagemonitor-prod.properties`: configuration for production environment

To tell stagemonitor, which environment is currently active, provide the Java system property `stagemonitor.property.overrides=stagemonitor-<env>.properties`. 
See [[Defining Java System Properties]] for examples of how to do that on the command line, with Tomcat and JBoss.

# Java System Properties
As of 0.5.0, it is also possible to override any configuration setting you did in `stagemonitor.properties` with Java system properties. You can also choose to configure stagemonitor exclusively with system properties and not to have a `stagemonitor.properties` file.

See [[Defining Java System Properties]] for examples of how to define system properties on the command line, with Tomcat and JBoss.

# Environment variables
You can also use environment variables to configure stagemonitor. Due to different naming conventions, the config keys have to be upper-cased and all dots have to be replaced with underscores. Example: to specify the config key `stagemonitor.active` as a environment variable, it has to be named `STAGEMONITOR_ACTIVE`.

# Elasticsearch
As of stagemonitor 0.10.0, you can use elasticsearch as a central store for your configuration. See [Elasticsearch configuration source profiles](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#elasticsearch-configuration-source-profiles) on how to activate this.

---

See [[Configuration Options]] for all available configuration parameters.
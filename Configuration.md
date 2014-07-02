# Configuration
## With `stagemonitor.properties`
To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application.

## With Java System Properties
As of 0.5.0, it is also possible to override any configuration setting with Java system properties. You can also choose to configure stagemonitor exclusively with system properties with no `stagemonitor.properties` file.

### Defining System Properties on the Command Line
`java -DsystemPropertyKey=value ...`

### Defining System Properties with Tomcat
#### Linux
Create `tomcat-dir/bin/setenv.sh`
Add line:
`CATALINA_OPTS="$CATALINA_OPTS -DsystemPropertyKey=value"`

#### Windows
Create `tomcat-dir/bin/setenv.bat`
Add line:
`set CATALINA_OPTS=%CATALINA_OPTS% -DsystemPropertyKey=value`

### Defining System Properties with JBoss
Edit standalone.xml:
```
<system-properties> 
    ... 
    <property name="DsystemPropertyKey" value="value"/>
    ...
</system-properties> 
```

## Environment specific configuration
If you want to configure stagemonitor differently depending on the environment, you can create a additional config file for each environment. Example:

`stagemonitor.properties`: shared configuration

`stagemonitor-dev.properties`: configuration for local development

`stagemonitor-prod.properties`: configuration for production environment

To tell stagemonitor, which environment is currently active, provide the Java system property `stagemonitor.property.overrides=stagemonitor-<env>.properties` as a VM argument. 
See [Defining System Properties on the Command Line](Configuration#Defining System Properties on the Command Line) for examples of how to do that on the command line, with Tomcat and JBoss.

---

See [[Configuration Options]] for all available configuration parameters.
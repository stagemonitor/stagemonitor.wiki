# Configuration
To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application.

## Environment specific configuration
If you want to configure stagemonitor differently depending on the environment, you can create a additional config file for each environment. Example:

`stagemonitor.properties`: shared configuration

`stagemonitor-dev.properties`: configuration for local development

`stagemonitor-prod.properties`: configuration for production environment

To tell stagemonitor, which environment is currently active, provide `-Dstagemonitor.property.overrides=<environment specific file>` as a VM argument. If you are using tomcat, you can place it in setenv.sh like this: `CATALINA_OPTS="$CATALINA_OPTS -Dstagemonitor.property.overrides=stagemonitor-<env>.properties"`

##  Configuration Options

### Options for monitoring Requests
|Configuration Key                                         | Default Value | Description|
|----------------------------------------------------------|---------------|------------|
|`stagemonitor.monitor.noOfWarmupRequests`                 | `0`           |Specifies the minimum number of requests that have to be issued against the application before metrics are collected.|
|`stagemonitor.monitor.warmupSeconds`                      | `0`           ||
|`stagemonitor.monitor.collectRequestStats`                | `true`        ||
|`stagemonitor.monitor.cpuTime`                            | `false`       ||
|`stagemonitor.monitor.spring.monitorOnlySpringMvcRequests`| `false`       ||

### Security relevant options
|Configuration Key                                         | Default Value | Description|
|----------------------------------------------------------|---------------|------------|
|`stagemonitor.monitor.http.collectHeaders`                | `true`        ||
|`stagemonitor.monitor.http.headers.excluded`              | `cookie`      ||
|`stagemonitor.monitor.http.queryparams.confidential.regex`| `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*`||

### Reporting options
|Configuration Key                                         | Default Value | Description|
|----------------------------------------------------------|---------------|------------|
|`stagemonitor.reporting.interval.console`                 | `60`          ||
|`stagemonitor.reporting.jmx`                              | `true`        ||
|`stagemonitor.reporting.interval.graphite`                | `60`          ||
|`stagemonitor.reporting.graphite.hostName`                |               ||
|`stagemonitor.reporting.graphite.port`                    | `2003`        ||


### Profiler options
|Configuration Key                                         | Default Value | Description|
|----------------------------------------------------------|---------------|------------|
|`stagemonitor.profiler.minExecutionTimeNanos`             | `100000`      ||
|`stagemonitor.profiler.callStackEveryXRequestsToGroup`    | `1`           ||
|`stagemonitor.profiler.logCallStacks`                     | `true`        ||
|`stagemonitor.profiler.callStacksTTL`                     | `1w`          ||


### Other options
|Configuration Key                                         | Default Value | Description|
|----------------------------------------------------------|---------------|------------|
|`stagemonitor.applicationName`                            |               ||
|`stagemonitor.instanceName`                               |               ||
|`stagemonitor.serverUrl`                                  |               ||
|`stagemonitor.metrics.excluded.pattern`                   |               ||
|`stagemonitor.groupUrls`                                  |               ||
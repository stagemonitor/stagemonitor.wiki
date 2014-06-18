# Configuration
To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application.

## Environment specific configuration
If you want to configure stagemonitor differently depending on the environment, you can create a additional config file for each environment. Example:

`stagemonitor.properties`: shared configuration

`stagemonitor-dev.properties`: configuration for local development

`stagemonitor-prod.properties`: configuration for production environment

To tell stagemonitor, which environment is currently active, provide `-Dstagemonitor.property.overrides  =<environment specific file>` as a VM argument. If you are using tomcat, you can place it in setenv.sh like this: `CATALINA_OPTS  ="$CATALINA_OPTS -Dstagemonitor.property.overrides  =stagemonitor-<env>.properties"`

##  Configuration Options
These are the currently available configruation options. They are displayed in the following format:
```
# Description
#
stagemonitor.config.key                                 = default value
```

### Options for monitoring Requests
```
# Specifies the minimum number of requests that have to be issued against the
# application before metrics are collected.
# 
stagemonitor.monitor.noOfWarmupRequests                  = 0 
         
# A timespan in seconds after the start of the server where no metrics are collected.
# 
stagemonitor.monitor.warmupSeconds                       = 0 
         
# Whether or not metrics about requests (Call Stacks, response times, errors status
# codes) should  be collected.
# 
stagemonitor.monitor.collectRequestStats                 = true   
    
# Whether or not a {@link com.codahale.metrics.Timer} for the cpu time of executions
# should be created.
# 
stagemonitor.monitor.cpuTime                             = false 
     
# Whether or not requests should be ignored, if they will not be handled by a Spring MVC
# controller method.
# This is handy, if you are not interested in the performance of serving static files.
# Setting this to <code>true</code> can also significantly reduce the amount of files
# (and thus storing space)Graphite will allocate.
# 
stagemonitor.monitor.spring.monitorOnlySpringMvcRequests   = false      
```
### Security relevant options
```
# Whether or not HTTP headers should be collected with a call  
# stack.
# 
stagemonitor.monitor.http.collectHeaders                   = true 
      
# A list of header names that should not be collected.
# 
stagemonitor.monitor.http.headers.excluded                 = cookie 

# deleted in 0.3.5 (also collects application/x-www-form-urlencoded request bodys)
# A list of query parameter name patterns that should not be collected.
# 
stagemonitor.monitor.http.queryparams.confidential.regex   = (?i).*pass.*, (?i).*credit.*, (?i).*pwd.*`

# since 0.3.5
# A list of request parameter name patterns that should not be collected.
#
# A request parameter is either a query string or a application/x-www-form-urlencoded request body
# (POST form content)
#
stagemonitor.monitor.http.requestparams.confidential.regex = (?i).*pass.*, (?i).*credit.*, (?i).*pwd.*
 
```
### Reporting options
```
# The amount of time between console reports (in seconds).
# To deactivate console reports, set this to a value below 1.
# 
stagemonitor.reporting.interval.console                  = 60  
       
# Whether or not to expose all metrics as MBeans.
# 
stagemonitor.reporting.jmx                               = true   
    
# The amount of time between the metrics are reported to graphite (in seconds).
# To deactivate graphite reporting, set this to a value below 1, or don't provide
# stagemonitor.reporting.graphite.hostName.
# 
stagemonitor.reporting.interval.graphite                 = 60  
       
# The name of the host where graphite is running
# This setting is mandatory, if you want to use the dashboard UI.
# 
stagemonitor.reporting.graphite.hostName            

# The port where carbon is listening.
# 
stagemonitor.reporting.graphite.port                     = 2003       
```
### Profiler options
```
# The minimal inclusive execution time of a method before it is included in a call
# stack.
# 
stagemonitor.profiler.minExecutionTimeNanos              = 100000  
   
# Defines after how many requests to a URL group a call stack should be collected.
# 
stagemonitor.profiler.callStackEveryXRequestsToGroup     = 1      
    
# Whether or not call stacks should be logged.
# 
stagemonitor.profiler.logCallStacks                      = true     
  
# When set, call stacks will be deleted automatically after the specified interval
# In case you do not specify a time unit like d (days), m (minutes), h (hours), ms
# (milliseconds)  or w (weeks), milliseconds is used as default unit.
# 
stagemonitor.profiler.callStacksTTL                      = 1w         
```
### Other options
```
# The name of the application
# Either this property or the display-name in web.xml is  
# mandatory!
# 
stagemonitor.applicationName 
                                         
# The instance name.
# If this property is not set, the instance name set to the first request's  
# javax.servlet.ServletRequest#getServerName()
# that means that the collection of metrics does not start before the first request
# is executed
# 
stagemonitor.instanceName    
                                         
# The URL of the elasticsearch server that stores the call stacks.
# If the URL is not provided, the call stacks won't get stored.
# 
stagemonitor.serverUrl     
                                           
# A comma separated list of metric names that should not be collected.
# 
stagemonitor.metrics.excluded.pattern   
                              
# Combine url paths by regex to a single url group.
# E.g. '(.*).js: *.js' combines all URLs that end with .js to a group named *.js.
# The metrics for all URLs matching the pattern are consolidated and shown in one row
# in the request table.
# The syntax is '<regex>: <group name>[, <regex>: <group name>]*'
# 
stagemonitor.groupUrls                                                

```

### EhCache options
```
# since 0.3.5
# The name of the ehcache to instrument
# (the value of the 'name' attribute of the 'ehcache' tag in ehcache.xml)
#
# don't set this property, if you haven't set the 'name' attribute
#
stagemonitor.ehcache.name
```
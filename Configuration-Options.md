See [[Configuration Sources]] on where to configure these options.

* [Web Plugin](#web-plugin)
* [Spring MVC Plugin](#spring-mvc-plugin)
* [Resteasy Plugin](#resteasy-plugin)
* [EhCache Plugin](#ehcache-plugin)
* [Request Monitor Plugin](#request-monitor-plugin)
* [JDBC Plugin](#jdbc-plugin)
* [Core](#core)

# Web Plugin

## Confidential request parameters (regex)

A list of request parameter name patterns that should not be collected.
A request parameter is either a query string or a application/x-www-form-urlencoded request body (POST form content)

Key: `stagemonitor.requestmonitor.http.requestparams.confidential.regex`

Default Value: `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*`

Tags: `security-relevant` 

## Collect HTTP headers

Whether or not HTTP headers should be collected with a call stack.

Key: `stagemonitor.requestmonitor.http.collectHeaders`

Default Value: `true`

Tags: `security-relevant` 

## Analyze user agent

Whether or not the user-agent header should be parsed and analyzed to get information about the browser, device type and operating system.

Key: `stagemonitor.requestmonitor.http.parseUserAgent`

Default Value: `true`

## Do not collect headers

A list of (case insensitive) header names that should not be collected.

Key: `stagemonitor.requestmonitor.http.headers.excluded`

Default Value: `cookie, authorization, X-Stagemonitor-Show-Widget`

Tags: `security-relevant` 

## In browser widget enabled

If active, stagemonitor will inject a widget in the web site containing the call tree. If disabled, you can still enable it for authorized users by sending the HTTP header `X-Stagemonitor-Show-Widget: <stagemonitor.password>`. You can use browser plugins like Modify Headers for this. Note: if `stagemonitor.password` is set to an empty string, you can't disable the widget.
Requires Servlet-Api >= 3.0

Key: `stagemonitor.web.widget.enabled`

Default Value: `true`

## Group URLs regex

Combine url paths by regex to a single url group.
E.g. `(.*).js: *.js` combines all URLs that end with `.js` to a group named `*.js`. The metrics for all URLs matching the pattern are consolidated and shown in one row in the request table. The syntax is `<regex>: <group name>[, <regex>: <group name>]*`

Key: `stagemonitor.groupUrls`

Default Value: `(.*).js$: *.js,
(.*).css$: *.css,
(.*).jpg$: *.jpg,
(.*).jpeg$: *.jpeg,
(.*).png$: *.png`

## Enable Real User Monitoring

The Real User Monitoring feature collects the browser, network and overall percieved execution time from the user's perspective. When activated, a piece of javascript will be injected to each html page that collects the data from real users and sends it back to the server. Servlet API 3.0 or higher is required for this.

Key: `stagemonitor.web.rum.enabled`

Default Value: `true`

## Collect Page Load Time data per request group

Whether or not browser, network and overall execution time should be collected per request group.
If set to true, four additional timers will be created for each request group to record the page rendering time, dom processing time, network time and overall time per request. If set to false, the times of all requests will be aggregated.

Key: `stagemonitor.web.collectPageLoadTimesPerRequest`

Default Value: `false`

## Excluded paths

Request paths that should not be monitored. A value of `/aaa` means, that all paths starting with `/aaa` should not be monitored. It's recommended to not monitor static resources, as they are typically not interesting to monitor but consume resources when you do.

Key: `stagemonitor.web.paths.excluded`

Default Value: `/VAADIN/, /HEARTBEAT/`

## Monitor only forwarded requests

Sometimes you only want to monitor forwarded requests, for example if you have a rewrite filter that translates a external URI (/a) to a internal URI (/b). If only /b should be monitored,set the value to true.

Key: `stagemonitor.web.monitorOnlyForwardedRequests`

Default Value: `false`

## Allowed origin

The Access-Control-Allow-Origin header value for the metrics servlet.

Key: `stagemonitor.web.metricsServlet.allowedOrigin`

Default Value: `null`

## The Jsonp callback parameter name

The name of the parameter used to specify the jsonp callback.

Key: `stagemonitor.web.metricsServlet.jsonpParameter`

Default Value: `null`

## Request Exception Attributes

Defines the list of attribute names to check on the HttpServletRequest when searching for an exception. 

Stagemonitor searches this list in order to see if any of these attributes are set on the request with an Exception object and then records that information on the request trace. If your web framework sets a different attribute outside of the defaults, you can add that attribute to this list to properly record the exception on the trace.

Key: `stagemonitor.requestmonitor.requestExceptionAttributes`

Default Value: `javax.servlet.error.exception, exception, org.springframework.web.servlet.DispatcherServlet.EXCEPTION`

***

# Spring MVC Plugin

## Monitor only SpringMVC requests

Whether or not requests should be ignored, if they will not be handled by a Spring MVC controller method.
This is handy, if you are not interested in the performance of serving static files. Setting this to true can also significantly reduce the amount of files (and thus storing space) Graphite will allocate.

Key: `stagemonitor.requestmonitor.spring.monitorOnlySpringMvcRequests`

Default Value: `false`

***

# Resteasy Plugin

## Monitor only Resteasy reqeusts

Whether or not requests should be ignored, if they will not be handled by a Resteasy resource method.
This is handy, if you are not interested in the performance of serving static files. Setting this to true can also significantly reduce the amount of files (and thus storing space) Graphite will allocate.

Key: `stagemonitor.requestmonitor.resteasy.monitorOnlyResteasyRequests`

Default Value: `false`

***

# EhCache Plugin

## EhCache cache name

The name of the ehcache to instrument (the value of the `name` attribute of the `ehcache` tag in ehcache.xml)

Key: `stagemonitor.ehcache.name`

Default Value: `null`

## Create timer for cache gets

If set to true, a timer for each cache will be created which measures the time to get a element from the cache. If you have a lot of caches, that could lead to a increased network and disk utilisation. If set to false, only a meter (which measures the rate) will be created

Key: `stagemonitor.ehcache.get.timer`

Default Value: `false`

***

# Request Monitor Plugin

## Number of warmup requests

the minimum number of requests that have to be issued against the application before metrics are collected

Key: `stagemonitor.requestmonitor.noOfWarmupRequests`

Default Value: `0`

## Number of warmup seconds

A timespan in seconds after the start of the server where no metrics are collected.

Key: `stagemonitor.requestmonitor.warmupSeconds`

Default Value: `0`

## Collect request stats

Whether or not metrics about requests (Call Stacks, response times, errors status codes) should be collected.

Key: `stagemonitor.requestmonitor.collectRequestStats`

Default Value: `true`

## Collect CPU time

Whether or not a timer for the cpu time of executions should be created.

Key: `stagemonitor.requestmonitor.cpuTime`

Default Value: `false`

## Activate Profiler

Whether or not the call tree profiler should be active.

Key: `stagemonitor.profiler.active`

Default Value: `true`

## Min execution time (nanos)

Don't show methods that executed faster than this value in the call tree (1 ms = 1,000,000 ns).

Key: `stagemonitor.profiler.minExecutionTimeNanos`

Default Value: `100000`

## Min execution time (%)

Don't show methods that executed faster than this value in the call tree (0.5 or 0,5 means 0.5%).

Key: `stagemonitor.profiler.minExecutionTimePercent`

Default Value: `0.5`

## Gather call tree every x requests to URL group

Defines after how many requests to a URL group a call tree should be collected.

Key: `stagemonitor.profiler.callStackEveryXRequestsToGroup`

Default Value: `1`

Tags: `deprecated` 

## Log call tree

Whether or not call stacks should be logged.

Key: `stagemonitor.profiler.logCallStacks`

Default Value: `false`

## Delete request traces after (days)

When set, call stacks will be deleted automatically after the specified days. Set to a negative value to never delete request traces.

Key: `stagemonitor.requestmonitor.deleteRequestTracesAfterDays`

Default Value: `7`

## Collect db time per request group

Whether or not db execution time should be collected per request group
If set to true, a timer will be created for each request to record the total db time per request.

Key: `stagemonitor.jdbc.collectDbTimePerRequest`

Default Value: `false`

## Business Transaction naming strategy

Defines how to name a business transaction that was detected by a method call. For example a Spring-MVC controller method or a method that is annotated with @MonitorRequests. METHOD_NAME_SPLIT_CAMEL_CASE: Say Hello CLASS_NAME_DOT_METHOD_NAME: HelloController.sayHello CLASS_NAME_HASH_METHOD_NAME: HelloController#sayHello 

Key: `stagemonitor.businessTransaction.namingStrategy`

Default Value: `METHOD_NAME_SPLIT_CAMEL_CASE`

## Anonymize IP Addresses

For IPv4 addresses, the last octet is set to zero. If the address is a IPv6 address, the last 80 bits (10 bytes) are set to zero. This is just like Google Analytics handles IP anonymization.

Key: `stagemonitor.anonymizeIPs`

Default Value: `true`

## Only report request traces with name to ES

Limits the reporting of request traces to Elasticsearch to requests with a certain name.

Key: `stagemonitor.requestmonitor.onlyReportRequestsWithNameToElasticsearch`

Default Value: ``

## Only report N requests per minute to ES

Limits the rate at which request traces are reported to Elasticsearch. Set to a value below 1 to deactivate ES reporting and to Integer.MAX_VALUE to always report.

Key: `stagemonitor.requestmonitor.onlyReportNRequestsPerMinuteToElasticsearch`

Default Value: `2147483647`

## Only log Elasticsearch request trace reports

If set to true, the request traces won't be reported to elasticsearch but instead logged in bulk format. The name of the logger is ElasticsearchRequestTraces. That way you can redirect the reporting to a separate log file and                                                                                       use logstash or a different external process to send the request traces to elasticsearch.

Key: `stagemonitor.requestmonitor.elasticsearch.onlyLogElasticsearchRequestTraceReports`

Default Value: `false`

***

# JDBC Plugin

## Collect SQLs in call tree

Whether or not sql statements should be included in the call stack.

Key: `stagemonitor.profiler.jdbc.collectSql`

Default Value: `true`

## Collect prepared statement parameters

Whether or not the prepared statement placeholders (?) should be replaced with the actual parameters.

Key: `stagemonitor.profiler.jdbc.collectPreparedStatementParameters`

Default Value: `true`

Tags: `security-relevant` 

## Class name of DataSource implementations

The class name of all known javax.sql.DataSource implementations. If your favourite implementation is not listed here, just add it to the list.

Key: `stagemonitor.instrument.jdbc.dataSource.implementations`

Default Value: `org.apache.tomcat.jdbc.pool.DataSource, org.apache.tomcat.dbcp.dbcp.PoolingDataSource, org.apache.commons.dbcp2.PoolingDataSource, org.apache.commons.dbcp.PoolingDataSource, com.mchange.v2.c3p0.AbstractPoolBackedDataSource, com.mchange.v2.c3p0.PoolBackedDataSource, com.mchange.v2.c3p0.ComboPooledDataSource, com.jolbox.bonecp.BoneCPDataSource, snaq.db.DBPoolDataSource, com.zaxxer.hikari.HikariDataSource, org.jboss.jca.adapters.jdbc.WrapperDataSource, org.springframework.jdbc.datasource.SingleConnectionDataSource, org.springframework.jdbc.datasource.DriverManagerDataSource, org.springframework.jdbc.datasource.SimpleDriverDataSource`

***

# Core

## Activate stagemonitor

If set to `false` stagemonitor will be completely deactivated.

Key: `stagemonitor.active`

Default Value: `true`

## Internal monitoring

If active, stagemonitor will collect internal performance data

Key: `stagemonitor.internal.monitoring`

Default Value: `false`

## Reporting interval console

The amount of time between console reports (in seconds). To deactivate console reports, set this to a value below 1.

Key: `stagemonitor.reporting.interval.console`

Default Value: `0`

## Metrics aggregation interval

The amount of time between all registered metrics are aggregated for a report on server shutdown that shows aggregated values for all metrics of the measurement session. To deactivate a aggregate report on shutdown, set this to a value below 1.

Key: `stagemonitor.reporting.interval.aggregation`

Default Value: `30`

## Expose MBeans

Whether or not to expose all metrics as MBeans.

Key: `stagemonitor.reporting.jmx`

Default Value: `true`

## Reporting interval graphite

The amount of time between the metrics are reported to graphite (in seconds).
To deactivate graphite reporting, set this to a value below 1, or don't provide stagemonitor.reporting.graphite.hostName.

Key: `stagemonitor.reporting.interval.graphite`

Default Value: `60`

Tags: `metrics-store` `graphite` 

## Graphite host name

The name of the host where graphite is running. This setting is mandatory, if you want to use the grafana dashboards.

Key: `stagemonitor.reporting.graphite.hostName`

Default Value: `null`

Tags: `metrics-store` `graphite` 

## Carbon port

The port where carbon is listening.

Key: `stagemonitor.reporting.graphite.port`

Default Value: `2003`

Tags: `metrics-store` `graphite` 

## InfluxDB URL

The URL of your InfluxDB installation.

Key: `stagemonitor.reporting.influxdb.url`

Default Value: `null`

Tags: `metrics-store` `influx-db` 

## InfluxDB database

The target database

Key: `stagemonitor.reporting.influxdb.db`

Default Value: `stagemonitor`

Tags: `metrics-store` `influx-db` 

## Reporting interval InfluxDb

The amount of time between the metrics are reported to InfluxDB (in seconds).

Key: `stagemonitor.reporting.interval.influxdb`

Default Value: `60`

Tags: `metrics-store` `influx-db` 

## Reporting interval Elasticsearch

The amount of time between the metrics are reported to Elasticsearch (in seconds).

Key: `stagemonitor.reporting.interval.elasticsearch`

Default Value: `60`

Tags: `metrics-store` `elasticsearch` 

## Only log Elasticsearch metric reports

If set to true, the metrics won't be reported to elasticsearch but instead logged in bulk format. The name of the logger is ElasticsearchMetrics. That way you can redirect the reporting to a separate log file and use logstash or a different external process to send the metrics to elasticsearch.

Key: `stagemonitor.reporting.elasticsearch.onlyLogElasticsearchMetricReports`

Default Value: `false`

Tags: `metrics-store` `elasticsearch` 

## Delete ES metrics after (days)

The number of days after the metrics stored in elasticsearch should be deleted. Set below 1 to deactivate.

Key: `stagemonitor.reporting.elasticsearch.deleteMetricsAfterDays`

Default Value: `-1`

Tags: `metrics-store` `elasticsearch` 

## Activate Hot-Cold Architecture

Setting this to a value > 1 activates the hot-cold architecture described in https://www.elastic.co/blog/hot-warm-architecture where new data that is more frequently queried and updated is stored on beefy nodes (SSDs, more RAM and CPU). When the indexes reach a certain age, they are allocated on cold nodes. For this to work, you have to tag your beefy nodes with node.box_type: hot (either in elasticsearch.yml or start the node using ./bin/elasticsearch --node.box_type hot)and your historical nodes with node.box_type: cold.

Key: `stagemonitor.elasticsearch.hotColdArchitecture.moveToColdNodesAfterDays`

Default Value: `-1`

Tags: `metrics-store` `elasticsearch` 

## Application name

The name of the application.
Either this property or the display-name in web.xml is mandatory!

Key: `stagemonitor.applicationName`

Default Value: `null`

Tags: `important` 

## Instance name

The instance name.
If this property is not set, the instance name set to the first request's javax.servlet.ServletRequest#getServerName()
That means that the collection of metrics does not start before the first request is executed!

Key: `stagemonitor.instanceName`

Default Value: `null`

Tags: `important` 

## Elasticsearch URL

The URL of the elasticsearch server that stores the call stacks. If the URL is not provided, the call stacks won't get stored.

Key: `stagemonitor.elasticsearch.url`

Default Value: `null`

## Elasticsearch configuration source profiles

Set configuration profiles of configuration stored in elasticsearch as a centralized configuration source that can be shared between multiple server instances. Set the profiles appropriate to the current environment e.g. `production,common`, `local`, `test`, ... The configuration will be stored under `{stagemonitor.elasticsearch.url}/stagemonitor/configuration/{configurationSourceProfile}`.

Key: `stagemonitor.elasticsearch.configurationSourceProfiles`

Default Value: ``

## Deactivate stagemonitor if elasticsearch configuration source is down

Set to true if stagemonitor should be deactivated if stagemonitor.elasticsearch.configurationSourceProfiles is set but elasticsearch can't be reached under stagemonitor.elasticsearch.url. Defaults to true to prevent starting stagemonitor with wrong configuration.

Key: `stagemonitor.elasticsearch.configurationSource.deactivateStagemonitorIfEsIsDown`

Default Value: `true`

## Excluded metrics (regex)

A comma separated list of metric names that should not be collected.

Key: `stagemonitor.metrics.excluded.pattern`

Default Value: ``

## Disabled plugins

A comma separated list of plugin names (the simple class name) that should not be active.

Key: `stagemonitor.plugins.disabled`

Default Value: ``

## Configuration reload interval

The interval in seconds a reload of all configuration sources is performed. Set to a value below `1` to deactivate periodic reloading the configuration.

Key: `stagemonitor.configuration.reload.interval`

Default Value: `60`

## Excluded packages

Exclude packages and their sub-packages from the instrumentation (for example the profiler).

Key: `stagemonitor.instrument.exclude`

Default Value: `antlr, aopalliance, asm, c3p0, ch.qos, com.amazon, com.codahale, com.fasterxml, com.github, com.google, com.maxmind, com.oracle, com.p6spy, com.rome, com.spartial, com.sun, c                                                                                                                         om.thoughtworks, com.vaadin, commons-, dom4j, eclipse, java., javax., junit, net.java, net.sf, net.sourceforge, nz.net, ognl, oracle, org.antlr, org.apache, org.aspectj, org.codehaus, org.eclipse, org.freemarker, org.glassfish, org.groovy, org.hibernate, org.hsqldb, org.jadira, org.javassist, org.jboss, org.jdom, org.joda, org.jsoup, org.json, org.unbescape, org.elasticsearch, org.slf4j, org.springframework, org.stagemonitor, org.thymeleaf, org.yaml, org.wildfly, org.zeroturnaround, org.xml, io.dropwizard, freemarker, javassist, uadetector, p6spy, rome, sun, xerces, xml, xmpp`

## Exclude containing

Exclude classes from the instrumentation (for example from profiling) that contain one of the following strings as part of their class name.

Key: `stagemonitor.instrument.excludeContaining`

Default Value: `$JaxbAccessor, $$, CGLIB, EnhancerBy, $Proxy`

## Included packages

The packages that should be included for instrumentation (for example the profiler). If this property is empty, all packages (except for the excluded ones) are instrumented. You can exclude subpackages of a included package via `stagemonitor.instrument.exclude`.

Key: `stagemonitor.instrument.include`

Default Value: ``

## Attach agent at runtime

Attaches the agent via the Attach API at runtime and retransforms all currently loaded classes.

Key: `stagemonitor.instrument.runtimeAttach`

Default Value: `true`

## Excluded Instrumenters

A list of the simple class names of StagemonitorJavassistInstrumenters that should not be applied

Key: `stagemonitor.instrument.excludedInstrumenter`

Default Value: ``

## Grafana URL

The URL of your Grafana 2.0 installation

Key: `stagemonitor.grafana.url`

Default Value: `null`

Tags: `grafana` 

## Grafana API Key

The API Key of your Grafana 2.0 installation. See http://docs.grafana.org/reference/http_api/#create-api-token how to create a key. The key has to have the admin role. This is necessary so that stagemonitor can automatically add datasources and dashboards to Grafana.

Key: `stagemonitor.grafana.apiKey`

Default Value: `null`

Tags: `grafana` 

## Thread Pool Queue Capacity Limit

Sets a limit to the number of pending tasks in the ExecutorServices stagemonitor uses. These are thread pools that are used for example to report request traces to elasticsearch. If elasticsearch is unreachable or your application encounters a spike in incoming requests this limit could be reached. It is used to prevent the queue from growing indefinitely. 

Key: `stagemonitor.threadPools.queueCapacityLimit`

Default Value: `1000`

Tags: `advanced` 

***

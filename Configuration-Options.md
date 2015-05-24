# Web Plugin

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

Default Value: `cookie, authorization`

Tags: `security-relevant` 

## Confidential request parameters (regex)

A list of request parameter name patterns that should not be collected.
A request parameter is either a query string or a application/x-www-form-urlencoded request body (POST form content)

Key: `stagemonitor.requestmonitor.http.requestparams.confidential.regex`

Default Value: `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*`

Tags: `security-relevant` 

## In browser widget enabled

If active, stagemonitor will inject a widget in the web site containing the calltrace metrics.
Requires Servlet-Api >= 3.0

Key: `stagemonitor.web.widget.enabled`

Default Value: `false`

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

Default Value: ``

## Monitor only forwarded requests

Sometimes you only want to monitor forwarded requests, for example if you have a rewrite filter that translates a external URI (/a) to a internal URI (/b). If only /b should be monitored,set the value to true.

Key: `stagemonitor.web.monitorOnlyForwardedRequests`

Default Value: `false`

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

## Expose MBeans

Whether or not to expose all metrics as MBeans.

Key: `stagemonitor.reporting.jmx`

Default Value: `true`

## Reporting interval graphite

The amount of time between the metrics are reported to graphite (in seconds).
To deactivate graphite reporting, set this to a value below 1, or don't provide stagemonitor.reporting.graphite.hostName.

Key: `stagemonitor.reporting.interval.graphite`

Default Value: `60`

## Graphite host name

The name of the host where graphite is running. This setting is mandatory, if you want to use the grafana dashboards.

Key: `stagemonitor.reporting.graphite.hostName`

Default Value: `null`

## Carbon port

The port where carbon is listening.

Key: `stagemonitor.reporting.graphite.port`

Default Value: `2003`

## Application name

The name of the application.
Either this property or the display-name in web.xml is mandatory!

Key: `stagemonitor.applicationName`

Default Value: `null`

## Instance name

The instance name.
If this property is not set, the instance name set to the first request's javax.servlet.ServletRequest#getServerName()
That means that the collection of metrics does not start before the first request is executed!

Key: `stagemonitor.instanceName`

Default Value: `null`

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

***

# JDBC Plugin

## Collect SQLs in call tree

Whether or not sql statements should be included in the call stack.

Key: `stagemonitor.profiler.jdbc.collectSql`

Default Value: `true`

## Collect prepared statement parameters

Whether or not the prepared statement placeholders (?) should be replaced with the actual parameters.

Key: `stagemonitor.profiler.jdbc.collectPreparedStatementParameters`

Default Value: `false`

Tags: `security-relevant` 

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

## Min execution time (nanos)

The minimal inclusive execution time in nanoseconds of a method to be included in a call stack.

Key: `stagemonitor.profiler.minExecutionTimeNanos`

Default Value: `100000`

## Gather call tree every x requests to URL group

Defines after how many requests to a URL group a call tree should be collected.

Key: `stagemonitor.profiler.callStackEveryXRequestsToGroup`

Default Value: `1`

## Log call tree

Whether or not call stacks should be logged.

Key: `stagemonitor.profiler.logCallStacks`

Default Value: `false`

## Request trace ttl

When set, call stacks will be deleted automatically after the specified interval
In case you do not specify a time unit like d (days), m (minutes), h (hours), ms (milliseconds) or w (weeks), milliseconds is used as default unit.

Key: `stagemonitor.requestmonitor.requestTraceTTL`

Default Value: `1w`

## Collect db time per request group

Whether or not db execution time should be collected per request group
If set to true, a timer will be created for each request to record the total db time per request.

Key: `stagemonitor.jdbc.collectDbTimePerRequest`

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

Default Value: `true`

***

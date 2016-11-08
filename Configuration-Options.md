Stagemonitor has a lot of configuration options which let you customize the behavior and tune the overhead stagemonitor imposes for different environments. If you are overwhelmed, look at the [[How should I configure stagemonitor?]] guide. All configuration options are categorized by their [plugin](#options-by-plugin) and some options are also associated with a [tag](#options-by-tag).

See [[Configuration Sources]] on where to configure these options.

# Overview
## All Plugins
* [Web Plugin](#web-plugin)
* [Spring MVC Plugin](#spring-mvc-plugin)
* [Resteasy Plugin](#resteasy-plugin)
* [EhCache Plugin](#ehcache-plugin)
* [Alerting](#alerting)
* [Request Monitor Plugin](#request-monitor-plugin)
* [JDBC Plugin](#jdbc-plugin)
* [Core](#core)

## Available Tags
`security-relevant` `deprecated` `privacy` `experimental` `elasticsearch` `external-requests` `metrics-store` `graphite` `influx-db` `important` `grafana` `advanced` `performance` 
# Options by Plugin
* [Web Plugin](#web-plugin)
 * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
 * [Collect HTTP headers](#collect-http-headers)
 * [Analyze user agent](#analyze-user-agent)
 * [Do not collect headers](#do-not-collect-headers)
 * [In browser widget enabled](#in-browser-widget-enabled)
 * [Group URLs regex](#group-urls-regex)
 * [Enable Real User Monitoring](#enable-real-user-monitoring)
 * [Collect Page Load Time data per request group](#collect-page-load-time-data-per-request-group)
 * [Excluded paths](#excluded-paths)
 * [Monitor only forwarded requests](#monitor-only-forwarded-requests)
 * [Allowed origin](#allowed-origin)
 * [The Jsonp callback parameter name](#the-jsonp-callback-parameter-name)
 * [Request Exception Attributes](#request-exception-attributes)
 * [Honor do not track header](#honor-do-not-track-header)
* [Spring MVC Plugin](#spring-mvc-plugin)
 * [Monitor only SpringMVC requests](#monitor-only-springmvc-requests)
* [Resteasy Plugin](#resteasy-plugin)
 * [Monitor only Resteasy reqeusts](#monitor-only-resteasy-reqeusts)
* [EhCache Plugin](#ehcache-plugin)
 * [EhCache cache name](#ehcache-cache-name)
 * [Create timer for cache gets](#create-timer-for-cache-gets)
* [Alerting](#alerting)
 * [Mute alerts](#mute-alerts)
 * [Threshold check frequency (sec)](#threshold-check-frequency-sec)
 * [Alert Subscriptions](#alert-subscriptions)
 * [Check Groups](#check-groups)
 * [SMTP Mailhost](#smtp-mailhost)
 * [SMTP-Password](#smtppassword)
 * [SMTP-User name](#smtpuser-name)
 * [SMTP-Protocol](#smtpprotocol)
 * [SMTP-Port](#smtpport)
 * [SMTP-From](#smtpfrom)
 * [Pushbullet Access Token](#pushbullet-access-token)
 * [Alerts HTML freemarker template](#alerts-html-freemarker-template)
 * [Alerts plain text freemarker template](#alerts-plain-text-freemarker-template)
 * [Alerts short description freemarker template](#alerts-short-description-freemarker-template)
* [Request Monitor Plugin](#request-monitor-plugin)
 * [Number of warmup requests](#number-of-warmup-requests)
 * [Number of warmup seconds](#number-of-warmup-seconds)
 * [Collect request stats](#collect-request-stats)
 * [Collect CPU time](#collect-cpu-time)
 * [Activate Profiler](#activate-profiler)
 * [Min execution time (nanos)](#min-execution-time-nanos)
 * [Min execution time (%)](#min-execution-time-)
 * [Activate Profiler Object Pooling](#activate-profiler-object-pooling)
 * [Only report N call trees per minute](#only-report-n-call-trees-per-minute)
 * [Log call tree](#log-call-tree)
 * [Delete request traces after (days)](#delete-request-traces-after-days)
 * [Collect external request time per request group](#collect-external-request-time-per-request-group)
 * [Business Transaction naming strategy](#business-transaction-naming-strategy)
 * [Anonymize IP Addresses](#anonymize-ip-addresses)
 * [Pseudonymize Usernames](#pseudonymize-usernames)
 * [Disclose users](#disclose-users)
 * [Only report request traces with name to ES](#only-report-request-traces-with-name-to-es)
 * [Only report N requests per minute to ES](#only-report-n-requests-per-minute-to-es)
 * [Only log Elasticsearch request trace reports](#only-log-elasticsearch-request-trace-reports)
 * [Exclude the Call Tree from Elasticsearch reports on x% of the fastest requests](#exclude-the-call-tree-from-elasticsearch-reports-on-x-of-the-fastest-requests)
 * [Unnest Exceptions](#unnest-exceptions)
 * [Ignore Exceptions](#ignore-exceptions)
 * [Confidential parameters (regex)](#confidential-parameters-regex)
 * [ES Request Index Template](#es-request-index-template)
 * [ES External Requests Index Template](#es-external-requests-index-template)
 * [Only report N external requests per minute to ES](#only-report-n-external-requests-per-minute-to-es)
 * [Exclude external requests from reporting on x% of the fastest external requests](#exclude-external-requests-from-reporting-on-x-of-the-fastest-external-requests)
 * [Exclude external requests from reporting when faster than x ms](#exclude-external-requests-from-reporting-when-faster-than-x-ms)
* [JDBC Plugin](#jdbc-plugin)
 * [Collect SQLs in call tree](#collect-sqls-in-call-tree)
 * [Collect prepared statement parameters](#collect-prepared-statement-parameters)
 * [Class name of DataSource implementations](#class-name-of-datasource-implementations)
* [Core](#core)
 * [Activate stagemonitor](#activate-stagemonitor)
 * [Internal monitoring](#internal-monitoring)
 * [Reporting interval console](#reporting-interval-console)
 * [Metrics aggregation interval](#metrics-aggregation-interval)
 * [Expose MBeans](#expose-mbeans)
 * [Reporting interval graphite](#reporting-interval-graphite)
 * [Graphite host name](#graphite-host-name)
 * [Carbon port](#carbon-port)
 * [InfluxDB URL](#influxdb-url)
 * [InfluxDB database](#influxdb-database)
 * [Reporting interval InfluxDb](#reporting-interval-influxdb)
 * [Reporting interval Elasticsearch](#reporting-interval-elasticsearch)
 * [Only log Elasticsearch metric reports](#only-log-elasticsearch-metric-reports)
 * [Delete ES metrics after (days)](#delete-es-metrics-after-days)
 * [Activate Hot-Cold Architecture](#activate-hotcold-architecture)
 * [Number of ES Replicas](#number-of-es-replicas)
 * [Number of ES Shards](#number-of-es-shards)
 * [Application name](#application-name)
 * [Instance name](#instance-name)
 * [Host name](#host-name)
 * [Elasticsearch URL](#elasticsearch-url)
 * [Elasticsearch configuration source profiles](#elasticsearch-configuration-source-profiles)
 * [Deactivate stagemonitor if elasticsearch configuration source is down](#deactivate-stagemonitor-if-elasticsearch-configuration-source-is-down)
 * [Excluded metric names](#excluded-metric-names)
 * [Disabled plugins](#disabled-plugins)
 * [Configuration reload interval](#configuration-reload-interval)
 * [Excluded packages](#excluded-packages)
 * [Exclude containing](#exclude-containing)
 * [Included packages](#included-packages)
 * [Attach agent at runtime](#attach-agent-at-runtime)
 * [Export generated classes with name](#export-generated-classes-with-name)
 * [Debug instrumentation](#debug-instrumentation)
 * [Excluded Instrumenters](#excluded-instrumenters)
 * [Grafana URL](#grafana-url)
 * [Grafana API Key](#grafana-api-key)
 * [Thread Pool Queue Capacity Limit](#thread-pool-queue-capacity-limit)
 * [ES Metrics Index Template](#es-metrics-index-template)
 * [Async initialize stagemonitor](#async-initialize-stagemonitor)
 * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)

# Options by Tag

* `security-relevant` 
 * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
 * [Collect HTTP headers](#collect-http-headers)
 * [Do not collect headers](#do-not-collect-headers)
 * [Confidential parameters (regex)](#confidential-parameters-regex)
 * [Collect prepared statement parameters](#collect-prepared-statement-parameters)
* `deprecated` 
 * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
* `privacy` 
 * [Honor do not track header](#honor-do-not-track-header)
 * [Anonymize IP Addresses](#anonymize-ip-addresses)
 * [Pseudonymize Usernames](#pseudonymize-usernames)
 * [Disclose users](#disclose-users)
* `experimental` 
 * [Activate Profiler Object Pooling](#activate-profiler-object-pooling)
* `elasticsearch` 
 * [ES Request Index Template](#es-request-index-template)
 * [ES External Requests Index Template](#es-external-requests-index-template)
 * [Reporting interval Elasticsearch](#reporting-interval-elasticsearch)
 * [Only log Elasticsearch metric reports](#only-log-elasticsearch-metric-reports)
 * [Delete ES metrics after (days)](#delete-es-metrics-after-days)
 * [Activate Hot-Cold Architecture](#activate-hotcold-architecture)
 * [Number of ES Replicas](#number-of-es-replicas)
 * [Number of ES Shards](#number-of-es-shards)
 * [Elasticsearch URL](#elasticsearch-url)
 * [ES Metrics Index Template](#es-metrics-index-template)
 * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)
* `external-requests` 
 * [Only report N external requests per minute to ES](#only-report-n-external-requests-per-minute-to-es)
 * [Exclude external requests from reporting on x% of the fastest external requests](#exclude-external-requests-from-reporting-on-x-of-the-fastest-external-requests)
 * [Exclude external requests from reporting when faster than x ms](#exclude-external-requests-from-reporting-when-faster-than-x-ms)
* `metrics-store` 
 * [Reporting interval graphite](#reporting-interval-graphite)
 * [Graphite host name](#graphite-host-name)
 * [Carbon port](#carbon-port)
 * [InfluxDB URL](#influxdb-url)
 * [InfluxDB database](#influxdb-database)
 * [Reporting interval InfluxDb](#reporting-interval-influxdb)
 * [Reporting interval Elasticsearch](#reporting-interval-elasticsearch)
 * [Only log Elasticsearch metric reports](#only-log-elasticsearch-metric-reports)
 * [Delete ES metrics after (days)](#delete-es-metrics-after-days)
 * [Activate Hot-Cold Architecture](#activate-hotcold-architecture)
 * [Number of ES Replicas](#number-of-es-replicas)
 * [Number of ES Shards](#number-of-es-shards)
 * [ES Metrics Index Template](#es-metrics-index-template)
* `graphite` 
 * [Reporting interval graphite](#reporting-interval-graphite)
 * [Graphite host name](#graphite-host-name)
 * [Carbon port](#carbon-port)
* `influx-db` 
 * [InfluxDB URL](#influxdb-url)
 * [InfluxDB database](#influxdb-database)
 * [Reporting interval InfluxDb](#reporting-interval-influxdb)
* `important` 
 * [Application name](#application-name)
 * [Instance name](#instance-name)
* `grafana` 
 * [Grafana URL](#grafana-url)
 * [Grafana API Key](#grafana-api-key)
* `advanced` 
 * [Thread Pool Queue Capacity Limit](#thread-pool-queue-capacity-limit)
 * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)
* `performance` 
 * [Async initialize stagemonitor](#async-initialize-stagemonitor)

# Web Plugin

## Deprecated: Confidential request parameters (regex)

Deprecated, use stagemonitor.requestmonitor.requestparams.confidential.regex instead.A list of request parameter name patterns that should not be collected.
A request parameter is either a query string or a application/x-www-form-urlencoded request body (POST form content)

Key: `stagemonitor.requestmonitor.http.requestparams.confidential.regex`

Default Value: `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*`

Tags: `security-relevant` `deprecated` 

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
Disconnected from the target VM, address: '127.0.0.1:52838', transport: 'socket'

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

## Honor do not track header

When set to true, requests that include the dnt header won't be reported. Depending on your use case you might not be required to stop reporting request traces even if dnt is set. See https://tools.ietf.org/html/draft-mayer-do-not-track-00#section-9.3

Key: `stagemonitor.web.honorDoNotTrackHeader`

Default Value: `false`

Tags: `privacy` 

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

# Alerting

## Mute alerts

If set to `true`, alerts will be muted.

Key: `stagemonitor.alerts.mute`

Default Value: `false`

## Threshold check frequency (sec)

The threshold check frequency in seconds.

Key: `stagemonitor.alerts.frequency`

Default Value: `60`

## Alert Subscriptions

The alert subscriptions.

Key: `stagemonitor.alerts.subscriptions`

Default Value: `{}`

## Check Groups

The check groups that contain thresholds for metrics.

Key: `stagemonitor.alerts.checks`

Default Value: `{}`

## SMTP Mailhost

null

Key: `stagemonitor.alerts.smtp.host`

Default Value: `null`

## SMTP-Password

null

Key: `stagemonitor.alerts.smtp.password`

Default Value: `null`

## SMTP-User name

null

Key: `stagemonitor.alerts.smtp.user`

Default Value: `null`

## SMTP-Protocol

null

Key: `stagemonitor.alerts.smtp.protocol`

Default Value: `smtp`

## SMTP-Port

null

Key: `stagemonitor.alerts.smtp.port`

Default Value: `25`

## SMTP-From

The from email address for sending notifications.

Key: `stagemonitor.alerts.smtp.from`

Default Value: `alert@stagemonitor.org`

## Pushbullet Access Token

The Access Token for the Pushbullet API. You can find it in your Pushbullet account settings.

Key: `stagemonitor.alerts.pushbullet.accessToken`

Default Value: `null`

## Alerts HTML freemarker template

null

Key: `stagemonitor.alerts.template.html`

Default Value: `<#-- @ftlvariable name="incident" type="org.stagemonitor.alerting.incident.Incident" -->
<h3>Incident for check ${incident.checkName}</h3>
First failure: ${incident.firstFailureAt?datetime?iso_local}<br>
<#if incident.resolvedAt??>
Resolved at: ${incident.resolvedAt?datetime?iso_local}<br>
</#if>
Old status: ${incident.oldStatus!'OK'}<br>
New status: ${incident.newStatus}<br>
<#if incident.failedChecks gt 0>Failing check<#if incident.failedChecks gt 1>s</#if>: ${incident.failedChecks}<br>
Hosts: ${incident.hosts?join(", ")}<br>
Instances: ${incident.instances?join(", ")}<br><br>

	<#if incident.checkResults?has_content>
<table>
	<thead>
	<tr>
		<th>Host</th>
		<th>Instance</th>
		<th>Status</th>
		<th>Description</th>
		<th>Current Value</th>
	</tr>
	</thead>
	<tbody>
		<#list incident.checkResults as results>
			<#assign measurementSession=results.measurementSession/>
			<#list results.getResults() as result>
			<tr>
				<td>${measurementSession.hostName}</td>
				<td>${measurementSession.instanceName}</td>
				<td>${result.status}</td>
				<td>${result.failingExpression}</td>
				<td>${result.currentValue}</td>
			</tr>
			</#list>
		</#list>
	</tbody>
</table>
	</#if>
</#if>
`

## Alerts plain text freemarker template

null

Key: `stagemonitor.alerts.template.plainText`

Default Value: `<#-- @ftlvariable name="incident" type="org.stagemonitor.alerting.incident.Incident" -->
Incident for check '${incident.checkName}':
First failure: ${incident.firstFailureAt?datetime?iso_local}
<#if incident.resolvedAt??>
Resolved at: ${incident.resolvedAt?datetime?iso_local}
</#if>
Old status: ${incident.oldStatus!'OK'}
New status: ${incident.newStatus}
<#if incident.failedChecks gt 0>Failing check<#if incident.failedChecks gt 1>s</#if>: ${incident.failedChecks}
Hosts: ${incident.hosts?join(", ")}
Instances: ${incident.instances?join(", ")}

Details:
<#list incident.checkResults as results>
<#assign measurementSession=results.measurementSession/>
<#list results.getResults() as result>
Host:			${measurementSession.hostName}
Instance:		${measurementSession.instanceName}
Status: 		${result.status}
Description:	${result.failingExpression}
Current value:	${result.currentValue}

</#list></#list></#if>`

## Alerts short description freemarker template

Used for example for the email subject.

Key: `stagemonitor.alerts.template.shortDescription`

Default Value: `[${incident.oldStatus!'OK'} -> ${incident.newStatus}] ${incident.checkName} has ${incident.failedChecks} failing check<#if incident.failedChecks gt 1>s</#if>`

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

## Activate Profiler Object Pooling

Activates the experimental object pooling feature for the profiler. When enabled, instances of CallStackElement are not garbage collected but put into an object pool when not needed anymore. When we need a new instance of CallStackElement, it is not created with `new CallStackElement()` but taken from the pool instead. This aims to reduce heap usage and garbage collections caused by stagemonitor.

Key: `stagemonitor.profiler.objectPooling`

Default Value: `false`

Tags: `experimental` 

## Only report N call trees per minute

Limits the rate at which call trees are collected. Set to a value below 1 to deactivate call tree recording and to 1000000 or higher to always collect.

Key: `stagemonitor.requestmonitor.onlyCollectNCallTreesPerMinute`

Default Value: `1000000.0`

## Log call tree

Whether or not call stacks should be logged.

Key: `stagemonitor.profiler.logCallStacks`

Default Value: `false`

## Delete request traces after (days)

When set, call stacks will be deleted automatically after the specified days. Set to a negative value to never delete request traces.

Key: `stagemonitor.requestmonitor.deleteRequestTracesAfterDays`

Default Value: `7`

## Collect external request time per request group

Whether or not the execution time of external should be collected per request group
If set to true, a timer will be created for each request to record the total db time per request.

Key: `stagemonitor.requestmonitor.collectExternalRequestTimePerRequest`

Default Value: `false`

## Business Transaction naming strategy

Defines how to name a business transaction that was detected by a method call. For example a Spring-MVC controller method or a method that is annotated with @MonitorRequests. METHOD_NAME_SPLIT_CAMEL_CASE: Say Hello CLASS_NAME_DOT_METHOD_NAME: HelloController.sayHello CLASS_NAME_HASH_METHOD_NAME: HelloController#sayHello 

Key: `stagemonitor.businessTransaction.namingStrategy`

Default Value: `METHOD_NAME_SPLIT_CAMEL_CASE`

## Anonymize IP Addresses

For IPv4 addresses, the last octet is set to zero. If the address is a IPv6 address, the last 80 bits (10 bytes) are set to zero. This is just like Google Analytics handles IP anonymization.

Key: `stagemonitor.anonymizeIPs`

Default Value: `true`

Tags: `privacy` 

## Pseudonymize Usernames

Stagemonitor collects the user names which may be a privacy issue. If set to true, the user name will be pseudonymized (SHA1 hashed).

Key: `stagemonitor.pseudonymize.username`

Default Value: `false`

Tags: `privacy` 

## Disclose users

When you pseudonymize user names and detect that a specific user seems malicious, you can disclose their real user name to make further investigations. Also, the IP won't be anonymized anymore for these users. If pseudonymizing user names is active you can specify a list of user name pseudonyms to disclose. If not, just use the plain user names to disclose their IP address.

Key: `stagemonitor.disclose.users`

Default Value: ``

Tags: `privacy` 

## Only report request traces with name to ES

Limits the reporting of request traces to Elasticsearch to requests with a certain name.

Key: `stagemonitor.requestmonitor.onlyReportRequestsWithNameToElasticsearch`

Default Value: ``

## Only report N requests per minute to ES

Limits the rate at which request traces are reported to Elasticsearch. Set to a value below 1 to deactivate ES reporting and to 1000000 or higher to always report.

Key: `stagemonitor.requestmonitor.onlyReportNRequestsPerMinuteToElasticsearch`

Default Value: `1000000.0`

## Only log Elasticsearch request trace reports

If set to true, the request traces won't be reported to elasticsearch but instead logged in bulk format. The name of the logger is ElasticsearchRequestTraces. That way you can redirect the reporting to a separate log file and use logstash or a different external process to send the request traces to elasticsearch.

Key: `stagemonitor.requestmonitor.elasticsearch.onlyLogElasticsearchRequestTraceReports`

Default Value: `false`

## Exclude the Call Tree from Elasticsearch reports on x% of the fastest requests

Exclude the Call Tree from Elasticsearch report when the request was faster faster than x percent of requests with the same request name. This helps to reduce the network and disk overhead as uninteresting Call Trees (those which are comparatively fast) are excluded.Example: set to 1 to always exclude the Call Tree and to 0 to always include it. With a setting of 0.85, the Call Tree will only be reported for the slowest 25% of the requests.

Key: `stagemonitor.requestmonitor.elasticsearch.excludeCallTreeFromElasticsearchReportWhenFasterThanXPercentOfRequests`

Default Value: `0.0`

## Unnest Exceptions

Some Exceptions are so called 'nested exceptions' which wrap the actual cause of the exception. A prominent example is Spring's NestedServletException. In those cases it makes sense to unnest the exception to see the actual cause in the request analysis dashboard.

Key: `stagemonitor.requestmonitor.unnestExeptions`

Default Value: `org.springframework.web.util.NestedServletException`

## Ignore Exceptions

The class names of exception to ignore. These exceptions won't show up in the request trace and won't cause the error flag of the request trace to be set to true.

Key: `stagemonitor.requestmonitor.ignoreExeptions`

Default Value: ``

## Confidential parameters (regex)

A list of request parameter name patterns that should not be collected.
In the context of a HTTP request, a request parameter is either a query string or a application/x-www-form-urlencoded request body (POST form content). In the context of a method invocation monitored with @MonitorRequests,this refers to the parameter name of the monitored method. Note that you have to compile your classeswith 'vars' debug information.

Key: `stagemonitor.requestmonitor.params.confidential.regex`

Default Value: `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*, (?i)pw`

Tags: `security-relevant` 

## ES Request Index Template

The classpath location of the index template that is used for the stagemonitor-requests-* indices. By specifying the location to your own template, you can fully customize the index template.

Key: `stagemonitor.requestmonitor.elasticsearch.requestIndexTemplate`

Default Value: `stagemonitor-elasticsearch-request-index-template.json`

Tags: `elasticsearch` 

## ES External Requests Index Template

The classpath location of the index template that is used for the stagemonitor-external-requests-* indices. By specifying the location to your own template, you can fully customize the index template.

Key: `stagemonitor.requestmonitor.elasticsearch.externalRequestsIndexTemplate`

Default Value: `stagemonitor-elasticsearch-external-requests-index-template.json`

Tags: `elasticsearch` 

## Only report N external requests per minute to ES

Limits the rate at which external request traces are reported to Elasticsearch. Set to a value below 1 to deactivate ES reporting and to 1000000 or higher to always report.

Key: `stagemonitor.requestmonitor.external.onlyReportNExternalRequestsPerMinute`

Default Value: `0.0`

Tags: `external-requests` 

## Exclude external requests from reporting on x% of the fastest external requests

Exclude the external request from Elasticsearch report when the request was faster faster than x percent of external requests with the same initiator (executedBy). This helps to reduce the network and disk overhead as uninteresting external requests (those which are comparatively fast) are excluded.Example: set to 1 to always exclude the external request and to 0 to always include it. With a setting of 0.85, the external request will only be reported for the slowest 25% of the requests.

Key: `stagemonitor.requestmonitor.external.excludeExternalRequestsWhenFasterThanXPercent`

Default Value: `0.0`

Tags: `external-requests` 

## Exclude external requests from reporting when faster than x ms

Exclude the external request from Elasticsearch report when the request was faster faster than x ms.

Key: `stagemonitor.requestmonitor.external.excludeExternalRequestsFasterThan`

Default Value: `0.0`

Tags: `external-requests` 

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

Default Value: `org.apache.tomcat.jdbc.pool.DataSource, org.apache.tomcat.dbcp.dbcp.PoolingDataSource, org.apache.tomcat.jdbc.pool.DataSourceProxy, org.apache.commons.dbcp2.PoolingDataSource, org.apache.commons.dbcp.PoolingDataSource, com.mchange.v2.c3p0.impl.AbstractPoolBackedDataSource, com.mchange.v2.c3p0.PoolBackedDataSource, com.mchange.v2.c3p0.ComboPooledDataSource, com.jolbox.bonecp.BoneCPDataSource, snaq.db.DBPoolDataSource, com.zaxxer.hikari.HikariDataSource, org.jboss.jca.adapters.jdbc.WrapperDataSource, org.springframework.jdbc.datasource.AbstractDriverBasedDataSource`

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

Default Value: `false`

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

## Number of ES Replicas

Sets the number of replicas of the Elasticsearch index templates.

Key: `stagemonitor.elasticsearch.numberOfReplicas`

Default Value: `null`

Tags: `metrics-store` `elasticsearch` 

## Number of ES Shards

Sets the number of shards of the Elasticsearch index templates.

Key: `stagemonitor.elasticsearch.numberOfShards`

Default Value: `null`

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

## Host name

The host name.
If this property is not set, the host name will default to resolving the host name for localhost, if this fails it will be loaded from the environment, either from COMPUTERNAME or HOSTNAME.

Key: `stagemonitor.hostName`

Default Value: `N51.local`

## Elasticsearch URL

A comma separated list of the Elasticsearch URLs that store the request traces and metrics.

Key: `stagemonitor.elasticsearch.url`

Default Value: ``

Tags: `elasticsearch` 

## Elasticsearch configuration source profiles

Set configuration profiles of configuration stored in elasticsearch as a centralized configuration source that can be shared between multiple server instances. Set the profiles appropriate to the current environment e.g. `production,common`, `local`, `test`, ... The configuration will be stored under `{stagemonitor.elasticsearch.url}/stagemonitor/configuration/{configurationSourceProfile}`.

Key: `stagemonitor.elasticsearch.configurationSourceProfiles`

Default Value: ``

## Deactivate stagemonitor if elasticsearch configuration source is down

Set to true if stagemonitor should be deactivated if stagemonitor.elasticsearch.configurationSourceProfiles is set but elasticsearch can't be reached under stagemonitor.elasticsearch.url. Defaults to true to prevent starting stagemonitor with wrong configuration.

Key: `stagemonitor.elasticsearch.configurationSource.deactivateStagemonitorIfEsIsDown`

Default Value: `true`

## Excluded metric names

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

Default Value: ``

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

## Export generated classes with name

A list of the fully qualified class names which should be exported to the file system after they have been modified by Byte Buddy. This option is useful to debug problems inside the generated class. Classes are exported to a temporary directory. The logs contain the information where the files are stored.

Key: `stagemonitor.instrument.exportGeneratedClassesWithName`

Default Value: ``

## Debug instrumentation

Set to true to log additional information and warnings during the instrumentation process.

Key: `stagemonitor.instrument.debug`

Default Value: `false`

## Excluded Instrumenters

A list of the simple class names of StagemonitorByteBuddyTransformers that should not be applied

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

## ES Metrics Index Template

The classpath location of the index template that is used for the stagemonitor-metrics-* indices. By specifying the location to your own template, you can fully customize the index template.

Key: `stagemonitor.reporting.elasticsearch.metricsIndexTemplate`

Default Value: `stagemonitor-elasticsearch-metrics-index-template.json`

Tags: `metrics-store` `elasticsearch` 

## Async initialize stagemonitor

When set to true, stagemonitor initializes asynchronously which improves the startup time of the application. In case when `stagemonitor.instanceName` is not set explicitly but should be read from the first request, setting this to true improves the performance of the first request.
WARNING: On JBoss this might lead to deadlocks on startup. See https://github.com/stagemonitor/stagemonitor/issues/179 for more details.

Key: `stagemonitor.init.async`

Default Value: `false`

Tags: `performance` 

## Elasticsearch availability check period (sec)

When set to a value > 0 stagemonitor periodically checks if Elasticsearch is available. When not available, stagemonitor won't try to send request traces to Elasticsearch which would fail anyway. This reduces heap usage as the request traces won't be queued up. It also avoids the logging of warnings when the queue is filled up to the limit (see 'stagemonitor.threadPools.queueCapacityLimit')

Key: `stagemonitor.elasticsearch.availabilityCheckPeriodSec`

Default Value: `5`

Tags: `elasticsearch` `advanced` 

***

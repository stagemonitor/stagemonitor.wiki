Stagemonitor has a lot of configuration options which let you customize the behavior and tune the overhead stagemonitor imposes for different environments. If you are overwhelmed, look at the [[How should I configure stagemonitor?]] guide. All configuration options are categorized by their [plugin](#options-by-plugin) and some options are also associated with a [tag](#options-by-tag).

See [[Configuration Sources]] on where to configure these options.

# Overview
## All Plugins
* [Alerting](#alerting)
* [Core](#core)
* [EhCache Plugin](#ehcache-plugin)
* [Elasticsearch trace storage plugin](#elasticsearch-trace-storage-plugin)
* [JDBC Plugin](#jdbc-plugin)
* [SOAP Tracing Plugin](#soap-tracing-plugin)
* [Servlet Plugin](#servlet-plugin)
* [Tracing Plugin](#tracing-plugin)

## Available Tags
`advanced` `deprecated` `elasticsearch` `experimental` `external-requests` `grafana` `graphite` `important` `influx-db` `metircs` `metrics-store` `privacy` `profiler` `reporting` `sampling` `security-relevant` 
# Options by Plugin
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
* [Core](#core)
  * [Activate stagemonitor](#activate-stagemonitor)
  * [Internal monitoring](#internal-monitoring)
  * [Reporting interval console](#reporting-interval-console)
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
  * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)
* [EhCache Plugin](#ehcache-plugin)
  * [EhCache cache name](#ehcache-cache-name)
  * [Create timer for cache gets](#create-timer-for-cache-gets)
* [Elasticsearch trace storage plugin](#elasticsearch-trace-storage-plugin)
  * [Only log Elasticsearch request trace reports](#only-log-elasticsearch-request-trace-reports)
  * [ES Request Span Template](#es-request-span-template)
  * [Delete spans after (days)](#delete-spans-after-days)
  * [Max batch size](#max-batch-size)
  * [Flush delay (ms)](#flush-delay-ms)
  * [Max span queue size](#max-span-queue-size)
* [JDBC Plugin](#jdbc-plugin)
  * [Collect SQLs in call tree](#collect-sqls-in-call-tree)
  * [Collect prepared statement parameters](#collect-prepared-statement-parameters)
  * [Class name of DataSource implementations](#class-name-of-datasource-implementations)
* [SOAP Tracing Plugin](#soap-tracing-plugin)
  * [Record SOAP client request messages](#record-soap-client-request-messages)
  * [Record SOAP client response messages](#record-soap-client-response-messages)
  * [Record SOAP incoming request messages](#record-soap-incoming-request-messages)
  * [Record SOAP outgoing response messages](#record-soap-outgoing-response-messages)
* [Servlet Plugin](#servlet-plugin)
  * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
  * [Collect HTTP headers](#collect-http-headers)
  * [Analyze user agent](#analyze-user-agent)
  * [Do not collect headers](#do-not-collect-headers)
  * [In browser widget enabled](#in-browser-widget-enabled)
  * [Group URLs regex](#group-urls-regex)
  * [Collect Page Load Time data per request group](#collect-page-load-time-data-per-request-group)
  * [Excluded paths (ant path style)](#excluded-paths-ant-path-style)
  * [Excluded paths (ant path style)](#excluded-paths-ant-path-style)
  * [Allowed origin](#allowed-origin)
  * [The Jsonp callback parameter name](#the-jsonp-callback-parameter-name)
  * [Monitor only SpringMVC requests](#monitor-only-springmvc-requests)
  * [Monitor only Resteasy reqeusts](#monitor-only-resteasy-reqeusts)
  * [Request Exception Attributes](#request-exception-attributes)
  * [Honor do not track header](#honor-do-not-track-header)
  * [Enable End User Spans](#enable-end-user-spans)
  * [Enable End User script injection](#enable-end-user-script-injection)
  * [Whitelisted client span tags](#whitelisted-client-span-tags)
  * [Use debug build of weasel](#use-debug-build-of-weasel)
  * [Client Span Script Cache Duration](#client-span-script-cache-duration)
* [Tracing Plugin](#tracing-plugin)
  * [Business Transaction naming strategy](#business-transaction-naming-strategy)
  * [Monitor scheduled tasks](#monitor-scheduled-tasks)
  * [Monitor async invocations](#monitor-async-invocations)
  * [Confidential parameters (regex)](#confidential-parameters-regex)
  * [Excluded tags](#excluded-tags)
  * [Activate Profiler](#activate-profiler)
  * [Min execution time (nanos)](#min-execution-time-nanos)
  * [Min execution time (%)](#min-execution-time-)
  * [Activate Profiler Object Pooling](#activate-profiler-object-pooling)
  * [Only report N call trees per minute](#only-report-n-call-trees-per-minute)
  * [Call Tree ASCII formatter](#call-tree-ascii-formatter)
  * [Anonymize IP Addresses](#anonymize-ip-addresses)
  * [Pseudonymize Usernames](#pseudonymize-usernames)
  * [Disclose users](#disclose-users)
  * [Log spans](#log-spans)
  * [Report Async](#report-async)
  * [Track Metrics Async](#track-metrics-async)
  * [Unnest Exceptions](#unnest-exceptions)
  * [Ignore Exceptions](#ignore-exceptions)
  * [Only report these operation names](#only-report-these-operation-names)
  * [Rate limit for spans per minute](#rate-limit-for-spans-per-minute)
  * [Sampling probability for traces in %](#sampling-probability-for-traces-in-)
  * [Sampling probability for spans in % per operation type](#sampling-probability-for-spans-in--per-operation-type)
  * [Exclude the Call Tree from reports on x% of the fastest requests](#exclude-the-call-tree-from-reports-on-x-of-the-fastest-requests)
  * [Exclude external requests from reporting on x% of the fastest external requests](#exclude-external-requests-from-reporting-on-x-of-the-fastest-external-requests)
  * [Exclude external requests from reporting when faster than x ms](#exclude-external-requests-from-reporting-when-faster-than-x-ms)

# Options by Tag

## `metrics-store` 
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
## `graphite` 
 * [Reporting interval graphite](#reporting-interval-graphite)
 * [Graphite host name](#graphite-host-name)
 * [Carbon port](#carbon-port)
## `influx-db` 
 * [InfluxDB URL](#influxdb-url)
 * [InfluxDB database](#influxdb-database)
 * [Reporting interval InfluxDb](#reporting-interval-influxdb)
## `elasticsearch` 
 * [Reporting interval Elasticsearch](#reporting-interval-elasticsearch)
 * [Only log Elasticsearch metric reports](#only-log-elasticsearch-metric-reports)
 * [Delete ES metrics after (days)](#delete-es-metrics-after-days)
 * [Activate Hot-Cold Architecture](#activate-hotcold-architecture)
 * [Number of ES Replicas](#number-of-es-replicas)
 * [Number of ES Shards](#number-of-es-shards)
 * [Elasticsearch URL](#elasticsearch-url)
 * [ES Metrics Index Template](#es-metrics-index-template)
 * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)
 * [ES Request Span Template](#es-request-span-template)
## `important` 
 * [Application name](#application-name)
 * [Instance name](#instance-name)
## `grafana` 
 * [Grafana URL](#grafana-url)
 * [Grafana API Key](#grafana-api-key)
## `advanced` 
 * [Thread Pool Queue Capacity Limit](#thread-pool-queue-capacity-limit)
 * [Elasticsearch availability check period (sec)](#elasticsearch-availability-check-period-sec)
 * [Use debug build of weasel](#use-debug-build-of-weasel)
 * [Client Span Script Cache Duration](#client-span-script-cache-duration)
 * [Call Tree ASCII formatter](#call-tree-ascii-formatter)
 * [Report Async](#report-async)
 * [Track Metrics Async](#track-metrics-async)
## `reporting` 
 * [Only log Elasticsearch request trace reports](#only-log-elasticsearch-request-trace-reports)
 * [Log spans](#log-spans)
 * [Report Async](#report-async)
## `security-relevant` 
 * [Collect prepared statement parameters](#collect-prepared-statement-parameters)
 * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
 * [Collect HTTP headers](#collect-http-headers)
 * [Do not collect headers](#do-not-collect-headers)
 * [Confidential parameters (regex)](#confidential-parameters-regex)
## `deprecated` 
 * [Deprecated: Confidential request parameters (regex)](#deprecated-confidential-request-parameters-regex)
 * [Analyze user agent](#analyze-user-agent)
## `privacy` 
 * [Honor do not track header](#honor-do-not-track-header)
 * [Anonymize IP Addresses](#anonymize-ip-addresses)
 * [Pseudonymize Usernames](#pseudonymize-usernames)
 * [Disclose users](#disclose-users)
## `profiler` 
 * [Activate Profiler](#activate-profiler)
 * [Min execution time (nanos)](#min-execution-time-nanos)
 * [Min execution time (%)](#min-execution-time-)
 * [Activate Profiler Object Pooling](#activate-profiler-object-pooling)
 * [Only report N call trees per minute](#only-report-n-call-trees-per-minute)
 * [Call Tree ASCII formatter](#call-tree-ascii-formatter)
## `experimental` 
 * [Activate Profiler Object Pooling](#activate-profiler-object-pooling)
## `sampling` 
 * [Only report N call trees per minute](#only-report-n-call-trees-per-minute)
 * [Only report these operation names](#only-report-these-operation-names)
 * [Rate limit for spans per minute](#rate-limit-for-spans-per-minute)
 * [Sampling probability for traces in %](#sampling-probability-for-traces-in-)
 * [Sampling probability for spans in % per operation type](#sampling-probability-for-spans-in--per-operation-type)
 * [Exclude the Call Tree from reports on x% of the fastest requests](#exclude-the-call-tree-from-reports-on-x-of-the-fastest-requests)
 * [Exclude external requests from reporting on x% of the fastest external requests](#exclude-external-requests-from-reporting-on-x-of-the-fastest-external-requests)
 * [Exclude external requests from reporting when faster than x ms](#exclude-external-requests-from-reporting-when-faster-than-x-ms)
## `metircs` 
 * [Track Metrics Async](#track-metrics-async)
## `external-requests` 
 * [Exclude external requests from reporting on x% of the fastest external requests](#exclude-external-requests-from-reporting-on-x-of-the-fastest-external-requests)
 * [Exclude external requests from reporting when faster than x ms](#exclude-external-requests-from-reporting-when-faster-than-x-ms)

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

Key: `stagemonitor.alerts.smtp.host`

Default Value: `null`

## SMTP-Password

Key: `stagemonitor.alerts.smtp.password`

Default Value: `null`

## SMTP-User name

Key: `stagemonitor.alerts.smtp.user`

Default Value: `null`

## SMTP-Protocol

Key: `stagemonitor.alerts.smtp.protocol`

Default Value: `smtp`

## SMTP-Port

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

Key: `stagemonitor.alerts.template.html`

Default Value: 

```
<#-- @ftlvariable name="incident" type="org.stagemonitor.alerting.incident.Incident" -->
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

```

## Alerts plain text freemarker template

Key: `stagemonitor.alerts.template.plainText`

Default Value: 

```
<#-- @ftlvariable name="incident" type="org.stagemonitor.alerting.incident.Incident" -->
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

</#list></#list></#if>
```

## Alerts short description freemarker template

Used for example for the email subject.

Key: `stagemonitor.alerts.template.shortDescription`

Default Value: `[${incident.oldStatus!'OK'} -> ${incident.newStatus}] ${incident.checkName} has ${incident.failedChecks} failing check<#if incident.failedChecks gt 1>s</#if>`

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

Key: `stagemonitor.reporting.elasticsearch.hotColdArchitecture.moveToColdNodesAfterDays`

Default Value: `-1`

Tags: `metrics-store` `elasticsearch` 

## Number of ES Replicas

Sets the number of replicas of the Elasticsearch index templates.

Key: `stagemonitor.reporting.elasticsearch.numberOfReplicas`

Default Value: `0`

Tags: `metrics-store` `elasticsearch` 

## Number of ES Shards

Sets the number of shards of the Elasticsearch index templates.

Key: `stagemonitor.reporting.elasticsearch.numberOfShards`

Default Value: `1`

Tags: `metrics-store` `elasticsearch` 

## Application name

The name of the application.
It is highly recommended to set this to a short and descriptive name of you application. The dashboards provide a filter for the application name.

Key: `stagemonitor.applicationName`

Default Value: `My Application`

Tags: `important` 

## Instance name

The instance name.
The instance or stage of your application. For example prod, test, test1, dev. It's important to set this to a useful value because the dashboards provide filters for the instance.

Key: `stagemonitor.instanceName`

Default Value: `My Instance`

Tags: `important` 

## Host name

The host name.
If this property is not set, the host name will default to resolving the host name for localhost, if this fails it will be loaded from the environment, either from COMPUTERNAME, HOSTNAME or HOST. The dashboards provide a filter for the host name.

Key: `stagemonitor.hostName`

Default Value: `N51`

## Elasticsearch URL

A comma separated list of the Elasticsearch URLs that store spans and metrics. If your ES cluster is secured with basic authentication, you can use urls like https://user:password@example.com. The authentication information must be in application/x-www-form-urlencoded format. You can also specify default credentials (in plain text) with stagemonitor.reporting.elasticsearch.username and stagemonitor.reporting.elasticsearch.password.

Key: `stagemonitor.reporting.elasticsearch.url`

Default Value: `(no default value)`

Tags: `elasticsearch`

## Elasticsearch Username

The default username for all Elasticsearch URLs defined by stagemonitor.reporting.elasticsearch.url in plain text format.

Key: `stagemonitor.reporting.elasticsearch.username`

Default Value: `(no default value)`

Tags: `elasticsearch` 

## Elasticsearch Password

The default password for all Elasticsearch URLs defined by stagemonitor.reporting.elasticsearch.url in plain text format.

Key: `stagemonitor.reporting.elasticsearch.password`

Default Value: `(no default value)`

Tags: `elasticsearch` 

## Elasticsearch configuration source profiles

Set configuration profiles of configuration stored in elasticsearch as a centralized configuration source that can be shared between multiple server instances. Set the profiles appropriate to the current environment e.g. `common,prod`, `local`, `test`, ...When you provide multiple profiles, the later ones have precedence over the first ones. The configuration will be stored under `{stagemonitor.reporting.elasticsearch.url}/stagemonitor-configuration/configuration/{configurationSourceProfile}`.

Key: `stagemonitor.configuration.elasticsearch.configurationSourceProfiles`

Default Value: `(no default value)`

## Deactivate stagemonitor if elasticsearch configuration source is down

Set to true if stagemonitor should be deactivated if stagemonitor.configuration.elasticsearch.configurationSourceProfiles is set but elasticsearch can't be reached under stagemonitor.reporting.elasticsearch.url. Defaults to true to prevent starting stagemonitor with wrong configuration.

Key: `stagemonitor.configuration.elasticsearch.deactivateStagemonitorIfEsIsDown`

Default Value: `true`

## Excluded metric names

A comma separated list of metric names that should not be collected.

Key: `stagemonitor.metrics.excluded.pattern`

Default Value: `(no default value)`

## Disabled plugins

A comma separated list of plugin names (the simple class name) that should not be active.

Key: `stagemonitor.plugins.disabled`

Default Value: `(no default value)`

## Configuration reload interval

The interval in seconds a reload of all configuration sources is performed. Set to a value below `1` to deactivate periodic reloading the configuration.

Key: `stagemonitor.configuration.reload.interval`

Default Value: `60`

## Excluded packages

Exclude packages and their sub-packages from the instrumentation (for example the profiler).

Key: `stagemonitor.instrument.exclude`

Default Value: `(no default value)`

## Exclude containing

Exclude classes from the instrumentation (for example from profiling) that contain one of the following strings as part of their class name.

Key: `stagemonitor.instrument.excludeContaining`

Default Value: `$JaxbAccessor, $$, CGLIB, EnhancerBy, $Proxy`

## Included packages

The packages that should be included for instrumentation. All subpackages of the listed packages are included automatically. This property is required if you want to use the profiler, the @MonitorRequests annotation, the com.codahale.metrics.annotation.* annotations or similar features. You can exclude subpackages of a included package via `stagemonitor.instrument.exclude`. Example: `org.somecompany.package, com.someothercompany`

Key: `stagemonitor.instrument.include`

Default Value: `(no default value)`

## Attach agent at runtime

Attaches the agent via the Attach API at runtime and retransforms all currently loaded classes.

Key: `stagemonitor.instrument.runtimeAttach`

Default Value: `true`

## Export generated classes with name

A list of the fully qualified class names which should be exported to the file system after they have been modified by Byte Buddy. This option is useful to debug problems inside the generated class. Classes are exported to a temporary directory. The logs contain the information where the files are stored.

Key: `stagemonitor.instrument.exportGeneratedClassesWithName`

Default Value: `(no default value)`

## Debug instrumentation

Set to true to log additional information and warnings during the instrumentation process.

Key: `stagemonitor.instrument.debug`

Default Value: `false`

## Excluded Instrumenters

A list of the simple class names of StagemonitorByteBuddyTransformers that should not be applied

Key: `stagemonitor.instrument.excludedInstrumenter`

Default Value: `(no default value)`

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

Sets a limit to the number of pending tasks in the ExecutorServices stagemonitor uses. These are thread pools that are used for example to report spans to elasticsearch. If elasticsearch is unreachable or your application encounters a spike in incoming requests this limit could be reached. It is used to prevent the queue from growing indefinitely. 

Key: `stagemonitor.threadPools.queueCapacityLimit`

Default Value: `1000`

Tags: `advanced` 

## ES Metrics Index Template

The classpath location of the index template that is used for the stagemonitor-metrics-* indices. By specifying the location to your own template, you can fully customize the index template.

Key: `stagemonitor.reporting.elasticsearch.metricsIndexTemplate`

Default Value: `stagemonitor-elasticsearch-metrics-index-template.json`

Tags: `metrics-store` `elasticsearch` 

## Elasticsearch availability check period (sec)

When set to a value > 0 stagemonitor periodically checks if Elasticsearch is available. When not available, stagemonitor won't try send documents to Elasticsearch which would fail anyway. This reduces heap usage as the documents won't be queued up. It also avoids the logging of warnings when the queue is filled up to the limit (see 'stagemonitor.threadPools.queueCapacityLimit')

Key: `stagemonitor.reporting.elasticsearch.availabilityCheckPeriodSec`

Default Value: `5`

Tags: `elasticsearch` `advanced` 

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

# Elasticsearch trace storage plugin

## Only log Elasticsearch request trace reports

If set to true, the spans won't be reported to elasticsearch but instead logged in bulk format. The name of the logger is ElasticsearchSpanReporter. That way you can redirect the reporting to a separate log file and use logstash or a different external process to send the spans to elasticsearch.

Key: `stagemonitor.tracing.elasticsearch.onlyLogElasticsearchRequestTraceReports`

Default Value: `false`

Tags: `reporting` 

## ES Request Span Template

The classpath location of the index template that is used for the stagemonitor-spans-* indices. By specifying the location to your own template, you can fully customize the index template.

Key: `stagemonitor.tracing.elasticsearch.spanIndexTemplate`

Default Value: `stagemonitor-elasticsearch-span-index-template.json`

Tags: `elasticsearch` 

## Delete spans after (days)

When set, spans will be deleted automatically after the specified days. Set to a negative value to never delete spans.

Key: `stagemonitor.tracing.elasticsearch.deleteSpansAfterDays`

Default Value: `-1`

## Max batch size

The maximum number of spans which are batched into a single _bulk request to elasticsearch. If the span queue size exceeds the max batch size, a flush will be scheduled immediately. You can monitor the amount of reported spans and the actual batch sizes via the histogram elasticsearch_spans_bulk_size

Key: `stagemonitor.tracing.elasticsearch.reporter.maxBatchSize`

Default Value: `250`

## Flush delay (ms)

The maximum amount of time between two flushes.

Key: `stagemonitor.tracing.elasticsearch.reporter.flushDelayMs`

Default Value: `1000`

## Max span queue size

The maximum amount of elements in the span queue. If the queue is full and new spans arrive, they are dropped. You can monitor the amount of dropped spans via the counter elasticsearch_spans_dropped

Key: `stagemonitor.tracing.elasticsearch.reporter.maxSpanQueueSize`

Default Value: `1000`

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

# SOAP Tracing Plugin

## Record SOAP client request messages

When set to true, the SOAP message of client SOAP requests will be attached to the span.

Key: `stagemonitor.tracing.soap.client.recordRequestMessages`

Default Value: `false`

## Record SOAP client response messages

When set to true, the SOAP message of SOAP responses received by SOAP clients will be attached to the span.

Key: `stagemonitor.tracing.soap.client.recordResponseMessages`

Default Value: `false`

## Record SOAP incoming request messages

When set to true, the SOAP message of incoming SOAP requests will be attached to the span.

Key: `stagemonitor.tracing.soap.server.recordRequestMessages`

Default Value: `false`

## Record SOAP outgoing response messages

When set to true, the SOAP message of outgoing SOAP responses will be attached to the span.

Key: `stagemonitor.tracing.soap.server.recordResponseMessages`

Default Value: `false`

***

# Servlet Plugin

## Deprecated: Confidential request parameters (regex)

Deprecated, use stagemonitor.tracing.params.confidential.regex instead.A list of request parameter name patterns that should not be collected.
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

Whether or not the user-agent header should be parsed and analyzed to get information about the browser, device type and operating system. If you want to enable this option, you have to add a dependency on net.sf.uadetector:uadetector-resources:2014.10. As this library is no longer maintained, it is however recommended to use the Elasticsearch ingest user agent plugin. See https://www.elastic.co/guide/en/elasticsearch/plugins/master/ingest-user-agent.html

Key: `stagemonitor.requestmonitor.http.parseUserAgent`

Default Value: `false`

Tags: `deprecated` 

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

Default Value: 

```
(.*).js$: *.js,
(.*).css$: *.css,
(.*).jpg$: *.jpg,
(.*).jpeg$: *.jpeg,
(.*).png$: *.png
```

## Collect Page Load Time data per request group

Whether or not browser, network and overall execution time should be collected per request group.
If set to true, four additional timers will be created for each request group to record the page rendering time, dom processing time, network time and overall time per request. If set to false, the times of all requests will be aggregated.

Key: `stagemonitor.web.collectPageLoadTimesPerRequest`

Default Value: `false`

## Excluded paths (ant path style)

Request paths that should not be monitored. A value of `/aaa` means, that all paths starting with `/aaa` should not be monitored. It's recommended to not monitor static resources, as they are typically not interesting to monitor but consume resources when you do.

Key: `stagemonitor.web.paths.excluded`

Default Value: `/VAADIN/, /HEARTBEAT/, /favicon.ico`

## Excluded paths (ant path style)

Request paths that should not be monitored. A value of `/**/*.js` means, that all paths ending with `.js` should not be monitored. It's recommended to not monitor static resources, as they are typically not interesting to monitor but consume resources when you do. For more documentation, refer to https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/util/AntPathMatcher.html

Key: `stagemonitor.web.paths.excluded.antPattern`

Default Value: `/**/*.js, /**/*.css, /**/*.jpg, /**/*.jpeg, /**/*.png`

## Allowed origin

The Access-Control-Allow-Origin header value for the metrics servlet.

Key: `stagemonitor.web.metricsServlet.allowedOrigin`

Default Value: `null`

## The Jsonp callback parameter name

The name of the parameter used to specify the jsonp callback.

Key: `stagemonitor.web.metricsServlet.jsonpParameter`

Default Value: `null`

## Monitor only SpringMVC requests

Whether or not requests should be ignored, if they will not be handled by a Spring MVC controller method.
This is handy, if you are not interested in the performance of serving static files. Setting this to true can also significantly reduce the amount of files (and thus storing space) Graphite will allocate.

Key: `stagemonitor.requestmonitor.spring.monitorOnlySpringMvcRequests`

Default Value: `false`

## Monitor only Resteasy reqeusts

Whether or not requests should be ignored, if they will not be handled by a Resteasy resource method.
This is handy, if you are not interested in the performance of serving static files. Setting this to true can also significantly reduce the amount of files (and thus storing space) Graphite will allocate.

Key: `stagemonitor.requestmonitor.resteasy.monitorOnlyResteasyRequests`

Default Value: `false`

## Request Exception Attributes

Defines the list of attribute names to check on the HttpServletRequest when searching for an exception. 

Stagemonitor searches this list in order to see if any of these attributes are set on the request with an Exception object and then records that information on the span. If your web framework sets a different attribute outside of the defaults, you can add that attribute to this list to properly record the exception on the trace.

Key: `stagemonitor.requestmonitor.requestExceptionAttributes`

Default Value: `javax.servlet.error.exception, exception, org.springframework.web.servlet.DispatcherServlet.EXCEPTION`

## Honor do not track header

When set to true, requests that include the dnt header won't be reported. Depending on your use case you might not be required to stop reporting spans even if dnt is set. See https://tools.ietf.org/html/draft-mayer-do-not-track-00#section-9.3

Key: `stagemonitor.web.honorDoNotTrackHeader`

Default Value: `false`

Tags: `privacy` 

## Enable End User Spans

The End User Monitoring feature collects the browser, network and overall perceived execution time from the user's perspective. When activated, this application will be able to receive client spans. You probably want to enable `stagemonitor.eum.injection.enabled` too.

Key: `stagemonitor.eum.enabled`

Default Value: `false`

## Enable End User script injection

If enabled, stagemonitor will inject the client span collection scripts in the loaded page.

Key: `stagemonitor.eum.injection.enabled`

Default Value: `true`

## Whitelisted client span tags

Defines the list of client span tags, which a client shall be allowed to sent. Tags may be added by plugins and this configuration option. Tags neither provided by a plugin nor added by this configuration option are ignored. Syntax is `key: type`. Valid types are string, boolean and number. Example: `user: string, logged_in: boolean, age: number`

Key: `stagemonitor.eum.whitelistedClientSpanTags`

Default Value: `(no default value)`

## Use debug build of weasel

If set, stagemonitor will serve the debug build of weasel for end user monitoring. This should only be set to true, if you debug errors in the end user monitoring.

Key: `stagemonitor.eum.debugCollectionScript`

Default Value: `false`

Tags: `advanced` 

## Client Span Script Cache Duration

This configuration option sets how long the script shall be cached by browsers. The value entered is the cache duration in minutes. Entering 0 or a negative value will result in transmitting 'Cache-Control: no-cache'.

Key: `stagemonitor.eum.clientSpanScriptCacheDuration`

Default Value: `5`

Tags: `advanced` 

***

# Tracing Plugin

## Business Transaction naming strategy

Defines how to name a business transaction that was detected by a method call. For example a Spring-MVC controller method or a method that is annotated with @Traced. Split method name by camel case (e.g. Method Name): Say Hello ClassName.methodName: HelloController.sayHello ClassName#methodName: HelloController#sayHello 

Key: `stagemonitor.businessTransaction.namingStrategy`

Default Value: `METHOD_NAME_SPLIT_CAMEL_CASE`

## Monitor scheduled tasks

Set to true trace EJB (@Schedule) and Spring (@Scheduled) scheduled tasks.

Key: `stagemonitor.tracing.monitorScheduledTasks`

Default Value: `false`

## Monitor async invocations

Set to true trace EJB (@Asynchronous) and Spring (@Async) async invocations.

Key: `stagemonitor.tracing.monitorAsyncInvocations`

Default Value: `false`

## Confidential parameters (regex)

A list of request parameter name patterns that should not be collected.
In the context of a HTTP request, a request parameter is either a query string or a application/x-www-form-urlencoded request body (POST form content). In the context of a method invocation monitored with @Traced,this refers to the parameter name of the monitored method. Note that you have to compile your classeswith 'vars' debug information.

Key: `stagemonitor.tracing.params.confidential.regex`

Default Value: `(?i).*pass.*, (?i).*credit.*, (?i).*pwd.*, (?i)pw`

Tags: `security-relevant` 

## Excluded tags

A list of tags which should not be reported. Note that is not possible to exclude boolean tags. For example, if you don't want a particular call tree format to be reported, add call_tree_json or call_tree_ascii accordingly.

Key: `stagemonitor.tracing.tags.excluded`

Default Value: `(no default value)`

## Activate Profiler

Whether or not the call tree profiler should be active.

Key: `stagemonitor.profiler.active`

Default Value: `true`

Tags: `profiler` 

## Min execution time (nanos)

Don't show methods that executed faster than this value in the call tree (1 ms = 1,000,000 ns).

Key: `stagemonitor.profiler.minExecutionTimeNanos`

Default Value: `100000`

Tags: `profiler` 

## Min execution time (%)

Don't show methods that executed faster than this value in the call tree (0.5 or 0,5 means 0.5%).

Key: `stagemonitor.profiler.minExecutionTimePercent`

Default Value: `0.5`

Tags: `profiler` 

## Activate Profiler Object Pooling

Activates the experimental object pooling feature for the profiler. When enabled, instances of CallStackElement are not garbage collected but put into an object pool when not needed anymore. When we need a new instance of CallStackElement, it is not created with `new CallStackElement()` but taken from the pool instead. This aims to reduce heap usage and garbage collections caused by stagemonitor.

Key: `stagemonitor.profiler.objectPooling`

Default Value: `false`

Tags: `profiler` `experimental` 

## Only report N call trees per minute

Limits the rate at which call trees are collected. Set to a value below 1 to deactivate call tree recording and to 1000000 or higher to always collect.

Key: `stagemonitor.profiler.sampling.rateLimitPerMinute`

Default Value: `1000000.0`

Tags: `profiler` `sampling` 

## Call Tree ASCII formatter

Lets you choose how the method signatures in the ASCII call tree are formatted. It's also possible to supply a custom implementation.

Key: `stagemonitor.profiler.formatter`

Default Value: `org.stagemonitor.tracing.profiler.formatter.ShortSignatureFormatter`

Tags: `profiler` `advanced` 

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

Default Value: `(no default value)`

Tags: `privacy` 

## Log spans

Whether or not spans should be logged.

Key: `stagemonitor.tracing.reporting.log`

Default Value: `false`

Tags: `reporting` 

## Report Async

Set to true to report collected spans asynchronously. It's recommended to always set this to true. Otherwise the performance of your requests will suffer as spans are reported in band.

Key: `stagemonitor.tracing.report.async`

Default Value: `true`

Tags: `reporting` `advanced` 

## Track Metrics Async

Set to true to track response time metrics asynchronously.

Key: `stagemonitor.tracing.metrics.async`

Default Value: `true`

Tags: `metircs` `advanced` 

## Unnest Exceptions

Some Exceptions are so called 'nested exceptions' which wrap the actual cause of the exception. A prominent example is Spring's NestedServletException. In those cases it makes sense to unnest the exception to see the actual cause in the request analysis dashboard.

Key: `stagemonitor.tracing.unnestExeptions`

Default Value: `org.springframework.web.util.NestedServletException`

## Ignore Exceptions

The class names of exception to ignore. These exceptions won't show up in the span and won't cause the error flag of the span to be set to true.

Key: `stagemonitor.tracing.ignoreExeptions`

Default Value: `(no default value)`

## Only report these operation names

Limits the reporting of spans to operations with a certain name.

Key: `stagemonitor.tracing.sampling.onlyReportSpansWithName`

Default Value: `(no default value)`

Tags: `sampling` 

## Rate limit for spans per minute

Limits the rate at which spans are sampled (collected and reported). Set to a value <= 0 to sample no span and to 1000000 or higher to always sample. This is useful in combination with the percantage based sampling to prevent overwhelming the backend during peak times or DDOS attacks.

Important: this setting is only evaluated for root spans so that a whole trace is either sampledor not sampled.

Key: `stagemonitor.tracing.sampling.rateLimitPerMinute.default`

Default Value: `1000000.0`

Tags: `sampling` 

## Sampling probability for traces in %

Sets the percentage of traces which are sampled (collected and reported). When set to '0.01', only 1% of the traces will be sampled; when set to '1', all traces,including all spans will be sampled. Note that the maximum granularity is 1%.

Important: this setting is only evaluated for root spans so that a whole trace is either sampledor not sampled.

Key: `stagemonitor.tracing.sampling.percent.default`

Default Value: `1.0`

Tags: `sampling` 

## Sampling probability for spans in % per operation type

Sets the percentage of specific spans like 'jdbc' queries are collected and reported. When set to '0.01', only 1% of the spans will be reported; when set to '1', all spans will be reported. Note that the maximum granularity is 1%. If your application makes excessive use of for example jdbc queries, you might want to deactivate or rate limit the collection of spans.
Example: set `jdbc: 0.01` to only sample 1% of jdbc spans.

Important: this setting is evaluated for every span (not only the root span), regardless of thesampling decision of the trace. That means that you can exclude certain spans of a sampled tracebut also sample spans of a non sampled trace. Note that you will end up with incomplete traces.

Key: `stagemonitor.tracing.sampling.percent.perType`

Default Value: `(no default value)`

Tags: `sampling` 

## Exclude the Call Tree from reports on x% of the fastest requests

Exclude the Call Tree from report when the request was faster faster than x percent of requests with the same request name. This helps to reduce the network and disk overhead as uninteresting Call Trees (those which are comparatively fast) are excluded. Example: set to 1 to always exclude the Call Tree and to 0 to always include it. With a setting of 0.85, the Call Tree will only be reported for the slowest 25% of the requests.

Key: `stagemonitor.tracing.sampling.excludeCallTreeFromReportWhenFasterThanXPercentOfRequests`

Default Value: `0.0`

Tags: `sampling` 

## Exclude external requests from reporting on x% of the fastest external requests

Exclude the external request from reporting when the request was faster faster than x percent of external requests with the same initiator (executedBy). This helps to reduce the network and disk overhead as uninteresting external requests (those which are comparatively fast) are excluded.Example: set to 1 to always exclude the external request and to 0 to always include it. With a setting of 0.85, the external request will only be reported for the slowest 25% of the requests.

Key: `stagemonitor.tracing.external.excludeExternalRequestsWhenFasterThanXPercent`

Default Value: `0.0`

Tags: `external-requests` `sampling` 

## Exclude external requests from reporting when faster than x ms

Exclude the external request from reporting when the request was faster faster than x ms.

Key: `stagemonitor.tracing.external.excludeExternalRequestsFasterThan`

Default Value: `0.0`

Tags: `external-requests` `sampling` 

***


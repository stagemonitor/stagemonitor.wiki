# Why should I use Elasticsearch as a time series datasource?
One big advantage is that stagemonitor already uses Elasticsearch to store request traces, so you only have to install and operate one database. ES simple to install, scaleable, runs everywhere (even on a Raspberry Pi) and supports arbitrary strings as the metric name. No need to work around Graphite's limitations with something like this: `GET /index.html` -> `GET_|index:html`! If you want more details about ES as a TSDB I suggest reading the blog I wrote for Elastic: https://www.elastic.co/blog/elasticsearch-as-a-time-series-data-store

## Integration of Metrics, Analytics and Logging
Stagemonitor helps you to integrate request analysis, metric analysis and log analysis under one UI. You only have to also send your logs to Elasticsearch (for example with the help of logstash). In the Kibana 4 dashboards, you can then identify the use case with the highest error rate (for example 'View Item Detail'), analyze request traces for that use case and then filter the logs to only see entries for that particular request. This works because stagemonitor is setting the unique request id in the [Mapped Diagnostic Context](http://www.slf4j.org/manual.html#mdc) of slf4j, so you can filter all logs by request, application, instance and host.

# Index Management
## Hot Cold Architecture
Stagemonitor helps you to implement the so-called Hot Cold/Warm Architecture described in https://www.elastic.co/blog/hot-warm-architecture. The basic idea is that new data is more frequently queried and update, thus should stored on beefy nodes (SSDs, more RAM and CPU). When the indexes reach a certain age, they are allocated on cold nodes.

All you have to do is to mark your beefy nodes with box_type: hot. New indexes are then allocated to these nodes.
When an index gets older than 2 days, it gets allocated to nodes with box_type: cold
on that node the index will be optimized for storage efficiency, faster querying and recovery.
This process is triggered every night.

# Configuration
## Reporting interval Elasticsearch

The amount of time between the metrics are reported to Elasticsearch (in seconds).

Key: `stagemonitor.reporting.interval.elasticsearch`

Default Value: `60`

Tags: `metrics-store` `elasticsearch` 

## Delete ES metrics after (days)

The number of days after the metrics stored in elasticsearch should be deleted. Set below 1 to deactivate.

Key: `stagemonitor.reporting.elasticsearch.deleteMetricsAfterDays`

Default Value: `-1`

Tags: `metrics-store` `elasticsearch` 

## Elasticsearch URL

The URL of the elasticsearch server that stores the metrics.

Key: `stagemonitor.elasticsearch.url`

Default Value: `null`
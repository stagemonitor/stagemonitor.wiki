# Why should I use Elasticsearch as a time series datasource?
One big advantage is that stagemonitor already uses Elasticsearch to store request traces, so you only have to install and operate one database. ES is simple to install, scaleable, runs everywhere (even on a Raspberry Pi) and supports arbitrary strings as the metric name. No need to work around Graphite's limitations with something like this: `GET /index.html` -> `GET_|index:html`! If you want more details about ES as a TSDB I suggest reading the blog I wrote for Elastic: https://www.elastic.co/blog/elasticsearch-as-a-time-series-data-store

## Integration of Metrics, Analytics and Logging
Stagemonitor helps you to integrate request analysis, metric analysis and log analysis under one UI. You only have to also send your logs to Elasticsearch (for example with the help of logstash). In the Kibana 4 dashboards, you can then identify the use case with the highest error rate (for example 'View Item Detail'), analyze request traces for that use case and then filter the logs to only see entries for that particular request. This works because stagemonitor is setting the unique request id in the [Mapped Diagnostic Context](http://www.slf4j.org/manual.html#mdc) of slf4j, so you can filter all logs by request, application, instance and host.

# What happens if Elasticsearch goes down?
Stagemonitor won't affect your application in a negative way when your Elasticsearch cluster is unavailable. Your Elasticsearch cluster will [periodically be checked for availability](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#elasticsearch-availability-check-period-sec). When not available, stagemonitor won't try to send request traces and metrics to Elasticsearch.

To not block your requests, stagemonitor asynchronously reports the traces to Elasticsearch. After a request is completed, stagemonitor puts the trace in a queue where it will eventually be picked up by a reporting thread. The [size of this queue is limited](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#thread-pool-queue-capacity-limit). If it's full, new traces are discarded.This prevents the queue from growing indefinitely.

# Index Management

## Deleting old Data
Stagemonitor uses Elasticsearch to store two kinds of data.

There are `stagemonitor-metrics-*` indices which store metrics. Stagemonitor creates one index per day. You can [configure](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#delete-es-metrics-after-days) for how many days you want to store the metrics. 

There are also the `stagemonitor-spans-*` indices which store spans a.k.a tracing data. Stagemonitor creates one index per day. For these indices you can [configure](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#delete-spans-after-days) how long to store this kind of data as well.

**Attention**: By default, no data will be deleted. The implication is that sooner or later, your disk will be filled. Typical values are 30 days for metrics and 7 days for spans.

## Hot Cold Architecture
Stagemonitor helps you to implement the so-called Hot Cold/Warm Architecture described in https://www.elastic.co/blog/hot-warm-architecture. The basic idea is that new data is more frequently queried and update, thus should stored on beefy nodes (SSDs, more RAM and CPU). When the indexes reach a certain age, they are allocated on cold nodes.

All you have to do is to mark your beefy nodes with box_type: hot. New indexes are then allocated to these nodes.
When an index gets older than 2 days, it gets allocated to nodes with box_type: cold
on that node the index will be optimized for storage efficiency, faster querying and recovery.
This process is triggered every night.

# Configuration
 * [Reporting interval Elasticsearch](Configuration-Options#reporting-interval-elasticsearch)
 * [Only log Elasticsearch metric reports](Configuration-Options#only-log-elasticsearch-metric-reports)
 * [Delete ES metrics after (days)](Configuration-Options#delete-es-metrics-after-days)
 * [Activate Hot-Cold Architecture](Configuration-Options#activate-hot-cold-architecture)

# Gotchas
If you are writing metrics from a lot of different instances, it is recommended to increase the size of the bulk queue. Stagemonitor makes sure that metrics are always submitted at the same time on each server no matter when they where started (aka. quantization). This fixes a pitfall when reporting metrics to Elasticsearch or InfluxDB. See also my post that was published at the Grafana blog: https://grafana.com/blog/2016/03/09/how-to-effectively-use-the-elasticsearch-data-source-in-grafana-and-solutions-to-common-pitfalls/#incomplete. The only problem with this approach is that all servers are reporting in the exact same instant which means a lot of work for Elasticsearch. To mitigate these peaks, set this in your `elasticsearch.yml`:

A rule of thumb for a reasonable value is `number of reporters * 2 / count elasticsearch urls`

```yaml
threadpool:
    bulk:
        queue: 200 
```

You can even dynamically alter this value:

```bash
curl -XPUT localhost:9200/_cluster/settings -d '{
    "persistent" : {
        "threadpool.bulk.queue_size" : 200
    }
}'
```
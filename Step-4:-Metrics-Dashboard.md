# Versions 0.19.0 onwards
As you have already installed Elasticsearch and Kibana, there is nothing more you have to install to get started with the metics dashboards. 

## Customizing the Kibana Dashboards
If you want to customize a dashboard or a visualization, please save it under a different name. Otherwise stagemonitor cant't replace the dashboards with updated and improved versions.

## Configuration
The only thing you have to do is to set the reporting interval, i.e. how often you want to send metrics to Elasticsearch. This greatly influences the disk space needed to store the metrics. It's hard to exactly estimate how much space will be consumed as this depends on your application, but a rough approximation is 500MB/week if you report every 60 seconds. The config key is `stagemonitor.reporting.interval.elasticsearch`.

## Grafana
Stagemonitor also comes with a set of [Grafana](www.grafana.org) dashboards. The Grafana dashboards come with some nice extra features like snapshot sharing, authentication, multi tenancy, correct formatting of axis (bytes, percent, ...) and more. See http://grafana.org/features/ for more details. The Grafana team is currently working on a alerting feature. So in the future you will also be able to set alerting rules within the Grafana dashboards.

* [Install Grafana](http://docs.grafana.org/installation/)
* [Create an API token](http://docs.grafana.org/reference/http_api/#create-api-token) which has admin privileges. Stagemonitor needs this key in order to automatically configure the Datasource and to populate the dashboards for you. Set the Token with the configuration key `stagemonitor.grafana.apiKey`.
* Tell stagemonitor where your Grafana installation is running (set the `stagemonitor.grafana.url` configuration key)

## Why should I use Elasticsearch as a time series datasource?
One big advantage is that stagemonitor already uses Elasticsearch to store request traces, so you only have to install and operate one database. ES simple to install, scaleable, runs everywhere (even on a Raspberry Pi) and supports arbitrary strings as the metric name. No need to work around Graphite's limitations with something like this: `GET /index.html` -> `GET_|index:html`! If you want more details about ES as a TSDB I suggest reading the blog I wrote for Elastic: https://www.elastic.co/blog/elasticsearch-as-a-time-series-data-store

---

# Versions pre 0.19.0

See [[Graphite]]

***

Continue with [Next Steps](Next-Steps)
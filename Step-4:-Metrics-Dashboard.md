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

---

# Versions pre 0.19.0

To get more shiny dashboards and graphs, we first have to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/). Only Grafana 1 is supported for versions < 0.19.0.

## Install Graphite and Grafana

### Set up with stagemonitor-docker
The [stagemonitor-docker image](https://github.com/stagemonitor/stagemonitor-docker) already includes an installation of graphite. So if you already have the image running, there is nothing more to do.

### Manual setup
If you are not using the [stagemonitor-docker image](https://github.com/stagemonitor/stagemonitor-docker), you have to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/) at first. For Grafana you can use the same trick as with Kibana and place its contents under `<elasticsearch dir>/plugins/grafana/_site` to be able to access it under `http://localhost:9200/_plugin/grafana`.

## Configuration
After that, add the graphite hostname to `stagemonitor.properties` (just the host name, not prefixed with http://).
```
stagemonitor.reporting.graphite.hostName={graphite hostname}
```

The following table shows some examples for {graphite hostname}:

| type of graphite installation | graphite hostname |
|------------------------------------|-------------------|
| stagemonitor-docker on boot2docker | 192.168.59.103 |
| stagemonitor-docker on local linux machine | localhost |
| custom installation | graphite.example.com |

## Open Dashboards
You should now be able to open the preconfigured dashboards (via the folder symbol in the upper right corner) in Kibana, for example the Request Dashboard:
![request dashboard](https://cloud.githubusercontent.com/assets/2163464/3200110/1cf14602-ed77-11e3-8f6b-67251b8b53a2.PNG)

If you open the dashboards for the first time, you have to activate the filters manually as explained [here](https://github.com/stagemonitor/stagemonitor/wiki/Dashboards#filtering) for the dashboards to work due to a bug in grafana.


***

Continue with [Next Steps](Next-Steps)
Even though Elasticsearch is now the primary TSDB for stagemonitor, Graphite is still supported as well. One advantage of Graphite is that you can define retention policies so that the older a datapoint gets, the less space it takes (at the cost of precision). First we have to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/). Only Grafana 1 Dashboards are supported for Graphite.

# Install Graphite and Grafana

## Set up with stagemonitor-docker
The [stagemonitor-docker image](https://github.com/stagemonitor/stagemonitor-docker) already includes an installation of graphite. So if you already have the image running, there is nothing more to do.

## Manual setup
If you are not using the [stagemonitor-docker image](https://github.com/stagemonitor/stagemonitor-docker), you have to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/) at first. For Grafana you can use the same trick as with Kibana and place its contents under `<elasticsearch dir>/plugins/grafana/_site` to be able to access it under `http://localhost:9200/_plugin/grafana`.

# Configuration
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

# Open Dashboards
You should now be able to open the preconfigured dashboards (via the folder symbol in the upper right corner) in Kibana, for example the Request Dashboard:
![request dashboard](https://cloud.githubusercontent.com/assets/2163464/3200110/1cf14602-ed77-11e3-8f6b-67251b8b53a2.PNG)

If you open the dashboards for the first time, you have to activate the filters manually as explained [here](https://github.com/stagemonitor/stagemonitor/wiki/Dashboards#filtering) for the dashboards to work due to a bug in grafana.

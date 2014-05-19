# Step 4: Metrics Dashboard

We want moar dashboards and graphs!

The first step is to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/). For Grafana you can use the same trick as with Kibana and place its contents under `<elasticsearch dir>/plugins/grafana/_site` to be able to access it under `http://localhost:9200/_plugin/grafana`.

The second step is to add `stagemonitor.reporting.graphite.hostName=subdomain.your-graphite-host.tld` to `stagemonitor.properties` (just the host name, not prefixed with http://).

You should now be able to open the preconfigured dashboards in Kibana, for example the Request Dashboard:
![request_monitoring](https://cloud.githubusercontent.com/assets/2163464/2939553/a10bd0e8-d94e-11e3-9cd4-5ef34c5ed825.png)


***

Continue with [Next Steps](Next-Steps)
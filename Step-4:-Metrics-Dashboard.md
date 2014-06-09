We want moar dashboards and graphs!

If you are not using the [stagemonitor-docker image](https://github.com/stagemonitor/stagemonitor-docker), you have to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/) at first. For Grafana you can use the same trick as with Kibana and place its contents under `<elasticsearch dir>/plugins/grafana/_site` to be able to access it under `http://localhost:9200/_plugin/grafana`.

After that, add `stagemonitor.reporting.graphite.hostName=subdomain.your-graphite-host.tld` to `stagemonitor.properties` (just the host name, not prefixed with http://).

You should now be able to open the preconfigured dashboards in Kibana, for example the Request Dashboard:
![request dashboard](https://cloud.githubusercontent.com/assets/2163464/3200110/1cf14602-ed77-11e3-8f6b-67251b8b53a2.PNG)

If you open the dashboards for the first time, you have to activate the filters manually as explained [here](https://github.com/stagemonitor/stagemonitor/wiki/Dashboards#filtering) for the dashboards to work due to a bug in grafana.


***

Continue with [Next Steps](Next-Steps)
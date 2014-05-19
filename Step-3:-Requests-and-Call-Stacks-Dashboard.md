The log based approach is good for getting started, but don't we all love dashboards?

Stagemonitor integrates perfectly with [elasticsearch](http://www.elasticsearch.org/) and [Kibana](http://www.elasticsearch.org/overview/kibana/) to search and display request information and call stacks.
![recentrequests](https://cloud.githubusercontent.com/assets/2163464/2873213/08c4f504-d399-11e3-99d0-d68bbbf15e18.png)
![requestdetails](https://cloud.githubusercontent.com/assets/2163464/2873205/7e24947c-d398-11e3-966b-44bf2468505a.png)

At first, you have to download and setup [elasticsearch](http://www.elasticsearch.org/overview/elkdownloads/) and [Kibana](http://www.elasticsearch.org/overview/kibana/installation/). For Kibana you'll need a webserver. The quick and dirty way is to copy the Kibana files to `<elasticsearch dir>/plugins/kibana/_site`. That way you can access Kibana under `http://localhost:9200/_plugin/kibana` if you have started elasticsearch.

Add the following line in `stagemonitor.properties`:
```
stagemonitor.elasticsearch.url = <elastic search url (probably http://localhost:9200)>
```
Restart your server and you should be able to open the automatically added Request dashboard in Kibana.


***

Continue with [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
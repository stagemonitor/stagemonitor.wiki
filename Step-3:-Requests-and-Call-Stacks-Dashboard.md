The in browser widget is good for development, but what if I want to get historical metrics of my clustered application?

There is no need to parse logs to get information about your requests if you are using stagemonitor, as it integrates
perfectly with [elasticsearch](http://www.elasticsearch.org/) and [Kibana](http://www.elasticsearch.org/overview/kibana/)
to search and display request information and call stacks.

![recentrequests](https://cloud.githubusercontent.com/assets/2163464/3207952/c2e08e16-ee11-11e3-87fe-4eb2f761931c.png)

# Set up with our Docker Image
We have a docker image to get you started much quicker. The image automatically sets up the environment required for stagemonitor. That includes Graphite, Grafana, elasticsearch and Kibana. A [docker](http://docs.docker.io/) image is something like a VM, only much more lightweight and fast.

 * [Install docker](https://docs.docker.com/)
 * Follow the getting started instructions of the [stagemonitor docker image](https://github.com/stagemonitor/stagemonitor-docker#getting-started)

# Set up manually
At first, you have to download and setup [elasticsearch](http://www.elasticsearch.org/overview/elkdownloads/) and [Kibana](http://www.elasticsearch.org/overview/kibana/installation/). Currently only Kibana 3 is supported (support for Kibana 4 is in progress). For Kibana you'll need a webserver. The quick and dirty way is to copy the Kibana files to `<elasticsearch dir>/plugins/kibana/_site`. That way you can access Kibana under `http://localhost:9200/_plugin/kibana` if you have started elasticsearch.

# Configuration
Add the following line in `stagemonitor.properties`:
```
stagemonitor.elasticsearch.url = {elasticsearch url}
```

The following table shows some examples for the {elasticsearch url}:

| type of elasticsearch installation | elasticsearch url |
|------------------------------------|-------------------|
| local installation of elasticsearch | http://localhost:9200 |
| stagemonitor-docker on boot2docker | http://192.168.59.103:8888/elasticsearch |
| stagemonitor-docker on local linux machine | http://localhost:8888/elasticsearch |


Restart your monitored server and you should be able to open the automatically added Request dashboard in Kibana (http://192.168.59.103:8888/kibana/ if you use stagemonitor-docker).


***

Continue with [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
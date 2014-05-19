The log based approach is good for getting started, but don't we all love dashboards?

Stagemonitor integrates perfectly with [elasticsearch](http://www.elasticsearch.org/) and [Kibana](http://www.elasticsearch.org/overview/kibana/) to search and display request information and call stacks.
![recentrequests](https://cloud.githubusercontent.com/assets/2163464/2873213/08c4f504-d399-11e3-99d0-d68bbbf15e18.png)
![requestdetails](https://cloud.githubusercontent.com/assets/2163464/2873205/7e24947c-d398-11e3-966b-44bf2468505a.png)

# Set up with our Docker Image
We have a docker image to get you started much quicker. The image automatically sets up the environment required for stagemonitor. That includes Graphite, Grafana, elasticsearch and Kibana. A [docker](http://docs.docker.io/) image is something like a VM, only much more lightweight and fast. Note that docker it is not yet procution ready.

 * [Install docker](https://www.docker.io/gettingstarted/#h_installation)
 * Follow the getting started instructions of the [stagemonitor docker image](https://github.com/stagemonitor/stagemonitor-docker#getting-started)

# Set up manually
At first, you have to download and setup [elasticsearch](http://www.elasticsearch.org/overview/elkdownloads/) and [Kibana](http://www.elasticsearch.org/overview/kibana/installation/). For Kibana you'll need a webserver. The quick and dirty way is to copy the Kibana files to `<elasticsearch dir>/plugins/kibana/_site`. That way you can access Kibana under `http://localhost:9200/_plugin/kibana` if you have started elasticsearch.

# Configuration
Add the following line in `stagemonitor.properties`:
```
stagemonitor.elasticsearch.url = <elastic search url (probably http://localhost:9200)>
```
Restart your monitored server and you should be able to open the automatically added Request dashboard in Kibana (`http://localhost:8080/kibana/` if you use the docker file).


***

Continue with [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
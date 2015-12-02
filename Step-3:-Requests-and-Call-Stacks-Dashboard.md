The in browser widget is good for development, but what if I want to get historical metrics of my clustered application?

There is no need to parse logs to get information about your requests if you are using stagemonitor, as it integrates
perfectly with [elasticsearch](http://www.elasticsearch.org/) and [Kibana](http://www.elasticsearch.org/overview/kibana/)
to search and display request information and call stacks.

# Versions 0.19.0 onwards
Stagemonitor needs a database (Elasticsearch) to store the details of requests your server has processed (request traces) in order for you to analyze historical requests. You also need to install a front end that visualizes the request traces and lets you create custom dashboards (Kibana). Version 0.19.0+ brings support for Kibana 4. Kibana 3 is still supported, but deprecated.

## Install Elasticsearch and Kibana
### Set up manually
* Install [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)
* Install [Kibana](https://www.elastic.co/downloads/kibana)

### Set up with Docker Compose
* Install [Docker](https://docs.docker.com/engine/installation/)
* Install [docker-compose](https://docs.docker.com/compose/install/)

Create `docker-compose.yml`:

```yaml
elasticsearch:
  image: elasticsearch:2.1.0
  ports:
   - "9200:9200"
   - "9300:9300"
  volumes:
   - /var/data/docker/elasticsearch:/usr/share/elasticsearch/data # adjust the path before the colon to some local directory where the data should be stored at
  environment:
    - ES_HEAP_SIZE=6g # adjust heap size, should be half of your nodes RAM (max 30g)
  command: elasticsearch
    --cluster.name monitoring-cluster
    --node.box_type hot
    --index.number_of_replicas 0
    --network.publish_host &lt;ip of docker host&gt;
    --network.bind_host _non_loopback:ipv4_
    --discovery.zen.ping.unicast.hosts &lt;ip of other ES hosts&gt;
    --node.name es-monitoring-01
    --http.cors.enabled true
    --http.cors.allow-origin *
  log_driver: "json-file"
  log_opt: # log rotation
    max-size: "10m"
    max-file: "20"
kibana:
  image: kibana:4.3.0
  ports:
   - "5601:5601"
  links:
   - elasticsearch:elasticsearch
  log_driver: "json-file"
  log_opt: # log rotation
    max-size: "10m"
    max-file: "20"
```

Explanation of the arguments:

| Argument                      | Value description
|-------------------------------|--------------------|
| node.box_type _hot_             | '**hot**' for your beefy nodes with SSDs which hold the new indices, '**cold**' for historical nodes (see https://github.com/stagemonitor/stagemonitor/wiki/Elasticsearch#hot-cold-architecture)
| index.number_of_replicas _0_    | increase if you want backups (needs more disk space)
| network.publish_host _<ip of docker host>_ | **remove this whole line if you only have one Elasticsearch node**
| discovery.zen.ping.unicast.hosts _<ip of other ES hosts>_ | **remove this whole line if you only have one Elasticsearch node**
| node.name _es-monitoring-01_ | change for other nodes
| http.cors.enabled _true_ | optional, needed for browser tools like head or bigdesk
| http.cors.allow-origin _*_ | optional, needed for browser tools like head or bigdesk

### Run the containers
You may now run the containers via `docker-compose up` in the directory of `docker-compose.yml`.
To start the containers in the background run `docker-compose up -d`.

## Stagemonitor configuration
Add the following line in `stagemonitor.properties`:
```
stagemonitor.elasticsearch.url = {elasticsearch url}
```

The following table shows some examples for {elasticsearch url}:

| Type of Elasticsearch installation    | Elasticsearch URL         |
|---------------------------------------|---------------------------|
| local installation of elasticsearch   | [http://localhost:9200](http://localhost:9200) |
| docker-compose on local linux machine | [http://localhost:9200](http://localhost:9200) |
| docker-compose with docker toolbox    | http://192.168.99.100:9200 *|

`*` The IP can vary. Execute `docker-machine ip default` to see the actual IP if the default one doesn't work

## Using the Kibana Dashboard
Restart your monitored server and you should be able to open the automatically added 'Request Analysis' dashboard in Kibana.

| Type of Kibana installation           | Kibana URL                |
|---------------------------------------|---------------------------|
| local installation of Kibana          | [http://localhost:5601](http://localhost:5601) |
| docker-compose on local linux machine | [http://localhost:5601](http://localhost:5601) |
| docker-compose with docker toolbox    | http://192.168.99.100:5601|

`*` The IP can vary. Execute `docker-machine ip default` to see the actual IP if the default one doesn't work

After the first start, you are asked to configure the default index pattern for Kibana. You don't have to change the default index if you have already configured it.

<img width="755" alt="default index pattern" src="https://cloud.githubusercontent.com/assets/2163464/10999563/11a1416c-849d-11e5-87a3-e4be9e71838a.png">

See [[Request and Call Stack Dashboard]] for how to open and use the Dashboard.

## Customizing the Dashboards
If you want to customize a dashboard or a visualization, please save it under a different name. Otherwise stagemonitor cant't replace the dashboards with updated and improved versions.

---

# Versions pre 0.19.0
![recentrequests](https://cloud.githubusercontent.com/assets/2163464/3207952/c2e08e16-ee11-11e3-87fe-4eb2f761931c.png)

## Set up with our Docker Image
We have a docker image to get you started much quicker. The image automatically sets up the environment required for stagemonitor. That includes Graphite, Grafana, elasticsearch and Kibana. A [docker](http://docs.docker.io/) image is something like a VM, only much more lightweight and fast.

 * [Install docker](https://docs.docker.com/)
 * Follow the getting started instructions of the [stagemonitor docker image](https://github.com/stagemonitor/stagemonitor-docker#getting-started)

## Set up manually
At first, you have to download and setup [elasticsearch](http://www.elasticsearch.org/overview/elkdownloads/) and [Kibana](http://www.elasticsearch.org/overview/kibana/installation/). Currently only Kibana 3 is supported (support for Kibana 4 is in progress). For Kibana you'll need a webserver. The quick and dirty way is to copy the Kibana files to `<elasticsearch dir>/plugins/kibana/_site`. That way you can access Kibana under `http://localhost:9200/_plugin/kibana` if you have started elasticsearch.

## Configuration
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
As you have already installed Elasticsearch and Kibana and stagemonitor also uses Elasticsearch as a time series database, there is nothing more you have to install to get started with the metrics dashboards. 

## Customizing the Kibana Dashboards
If you want to customize a dashboard or a visualization, please save it under a different name. Otherwise stagemonitor can't replace the dashboards with updated and improved versions.

## Configuration
The only thing you have to do is to set the reporting interval, i.e. how often you want to send metrics to Elasticsearch. This greatly influences the disk space needed to store the metrics. It's hard to exactly estimate how much space will be consumed as this depends on your application, but a rough approximation is 500MB/week if you report every 60 seconds. The config key is `stagemonitor.reporting.interval.elasticsearch`.

## Grafana
Stagemonitor also offers preconfigured [Grafana](www.grafana.org) dashboards. The Grafana dashboards come with some nice extra features like snapshot sharing, authentication, multi tenancy, support for derivatives (e.g. Network I/O per second instead of total bytes sent/received), correct formatting of axis (bytes, percent, ...) and more. See http://grafana.org/features/ for more details. The Grafana team also is currently working on a alerting feature. So in the future you will also be able to set alerting rules within the Grafana dashboards.

### Install Grafana
 * [Manually](http://docs.grafana.org/installation/)
 * If you are already using the `docker-compose.yml` file from step 2, you can just add this:

```yaml
grafana:
  image: grafana/grafana:3.0.4
  ports:
    - "3000:3000"
  links:
    - elasticsearch:elasticsearch
  volumes:
   - /var/data/docker/grafana/lib:/var/lib/grafana # adjust the path before the colon to some local directory where the data should be stored at
   - /var/data/docker/grafana/log:/var/log/grafana # adjust the path before the colon to some local directory where the data should be stored at
  log_driver: "json-file"
  log_opt: # log rotation
    max-size: "10m"
    max-file: "20"
```
### Open Grafana
Grafana is now accessible at [http://localhost:3000](http://localhost:3000) (docker on linux or non-docker installation) or http://192.168.99.100:3000 `*` (docker toolbox). The default credentials are admin/admin. You probably don't see any dashboards yet, because you have to create an API token so that stagemonitor can populate dashboards in Grafana.

`*` Your docker IP may be different. Execute the command `docker-machine ip default` to get the actual IP.

## Import dashboards

### Automatically import dashboards on application start
* Create an API token which has admin privileges. Stagemonitor needs this key in order to automatically configure the Datasource and to populate the dashboards for you. 

![api_keys](https://cloud.githubusercontent.com/assets/2163464/11586235/f821a566-9a71-11e5-88b4-7124f848158b.png)

<img width="669" alt="bildschirmfoto 2015-11-18 um 16 24 13" src="https://cloud.githubusercontent.com/assets/2163464/11245019/f16e3710-8e10-11e5-83c8-167e43f4cb5a.png">
* Tell stagemonitor where your Grafana installation is running and set the API key (set the `stagemonitor.grafana.url` and `stagemonitor.grafana.apiKey` configuration keys in `stagemonitor.properties`)
* Restart and access your application. Now the stagemonitor dashboards and the Elasticsearch datasource are available.

Note that by using this method, the dashboards are overridden every time you start your application. That's why the dashboards are not editable by default. If you want to customize the dashboards, its recommended to save them under a different name. 

### Grafana app
If you don't want to give stagemonitor admin privileges to your Grafana installation, you can use the [stagemonitor Grafana app](https://grafana.net/plugins/stagemonitor-elasticsearch-app). That way you also have more control over when and which dashboards to update. 

---

# Versions pre 0.19.0

See [[Graphite]]

***

Continue with [Next Steps](Next-Steps)
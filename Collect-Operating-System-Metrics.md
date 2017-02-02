This guide explains how to collect operating system metrics with stagemonitor. 

## Include stagemonitor-os plugin to your application
The first option is to include the stagemonitor-os) plugin [![Maven Central](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-os/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-os) to your application. The disadvantage is, that your application has to run in order to collect and report the OS metrics and that you might collect the same metrics multiple times when you have several applications running on the same host. 

## stagemonitor-os as stadalone application
That's why it is possible to run stagemonitor-os as a standalone application.

Go to [![Maven Central](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-os/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-os) to download the latest release as tar or zip and unpack the archive. The distribution contains executable scripts for Unix based operating systems (`bin/stagemonitor-os`) and for Windows (`bin\stagemonitor-os.bat`).

To tell stagemonitor where to report the metrics to, you have to provide the configuration for the time series database you want to use (for example [[Elasticsearch]], [[InfluxDB]] or [[Graphite]]). There are several ways to specify the configuration options (see [[Configuration Sources]]). The easiest way is to add arguments to the start script.

Example for [[Elasticsearch]]:

```
bin/stagemonitor-os stagemonitor.elasticsearch.url=http://localhost:9200 stagemonitor.instanceName=os stagemonitor.applicationName=os
```

Example for [[Graphite]]:

```
bin/stagemonitor-os stagemonitor.reporting.graphite.hostName=192.168.59.103 stagemonitor.instanceName=os stagemonitor.applicationName=os
```

Another way is to put a `stagemonitor.properties` file into the folder the application is started from.

## Dashboard
This is how the Grafana dashboard looks like:

![host dashboard](https://cloud.githubusercontent.com/assets/2163464/21857312/46c357f4-d825-11e6-85d1-cd6ac64903df.png)

Documentation for the dashboard can be found [here](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-os/src/main/resources/grafana/ElasticsearchHostDashboardDocumentation.md)
This guide explains how to collect operating system metrics with stagemonitor. 

## Include stagemonitor-os plugin to your application
The first option is to include the stagemonitor-os plugin to your application. The disadvantage is, that your application has to run in order to collect and report the OS metrics and that you might collect the same metrics multiple times when you have several applications running on the same host. 

## stagemonitor-os as stadalone application
That's why it is possible to run stagemonitor-os as a standalone application.

Go to https://github.com/stagemonitor/stagemonitor/releases and select the latest release. Then download and unzip stagemonitor-os-\<version\>.zip. The distribution contains executable scripts for Unix based (`bin/stagemonitor-os`) and for Windows operating systems (`bin\stagemonitor-os.bat`).

To tell stagemonitor where to report the metrics to, you have to provide the graphite hostname and the elasticsearch url. There are several ways to specify the configuration options (see [[Configuration]]). The easiest way is to add arguments to the start script. Example:

```
bin/stagemonitor-os stagemonitor.reporting.graphite.hostName=192.168.59.103 "stagemonitor.elasticsearch.url = http://192.168.59.103:8888/elasticsearch"
```

Another way is to put a stagemonitor.properties file into the folder the application is started from.
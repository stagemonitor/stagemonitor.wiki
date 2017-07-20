Stagemonitor has a lot of configuration options that help you to manage the overhead in a very fine grained way.

This describes a conservative and risk free approach to introduce stagemonitor into your application. The approach is to first enable stagemonitor in development, then in QA and finally in production. See [[Configuration Sources]] on how to handle different configurations for different environments.

# Development settings
Start out using stagemonitor in development, use the in browser widget to get a better understanding of where time is spent to fix performance bugs before they reach production.

`stagemonitor-dev.properties`:
```properties
stagemonitor.profiler.active = true # default value
stagemonitor.web.widget.enabled=true # default value
```

# QA settings
If everything runs smoothly, proceed with monitoring your QA environment. Now Elasticsearch comes into play as you’ll want to store and analyze request traces and server metrics. The Kibana Request Analysis dashboard will help you to detect, diagnose and fix application errors and performance issues. You’ll probably want to have the profiler activated to be able to analyze the call tree of particular requests in Kibana.

`stagemonitor-qa.properties`:
```properties
stagemonitor.elasticsearch.url=<your-es-url>
```

# Production settings
Now we’re ready for prime time. To impose the lowest overhead possible, we’ll deactivate the profiler and the reporting of request traces. So we’ll only be able to see performance graphs in the Kibana or Grafana dashboards (http://www.stagemonitor.org/#grafana-dashboards). Stagemonitor now periodically reports metrics to Elasticsearch. The overhead is negligible because only a few timestamps are collected. Stagemonitor uses the metrics (http://metrics.dropwizard.io) library to track the performance of each individual use case/business transaction like 'Search' or 'View Item Detail‘. The metrics library has a very low memory overhead as it just holds a representative sample of about 1000 response times (in a double[]) per timer to compute the relevant statistics (percentiles, avg, std, mean, ...).

`stagemonitor-prod.properties`:
```properties
# we don’t want customers to see the widget
stagemonitor.web.widget.enabled=false 
# activate the widget in production for authorized people
stagemonitor.password= <some random string for example an uuid> 
stagemonitor.tracing.sampling.percent.default=0
# Controls how often metrics should be reported. Thus it controls the network and disk space overhead of stagemonitor.
stagemonitor.reporting.interval.elasticsearch= 
```

If you still have doubts about the performance of a specific feature or stagemonitor in general, consider starting to activate that feature on only one cluster node and compare the performance of the different nodes.

## Collecting request traces in production
If you have a low to medium traffic site, you probably get away with collecting and storing each individual request trace. But on high traffic sites, you might want to report only a fraction of requests. This technique is called sampling. With stagemonitor, you can limit the percentage of spans which are sent to Elasticsearch. There are more options for sampling which you can find [here](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#sampling).

```properties
stagemonitor.tracing.sampling.percent.default=0.1
```

## Collecting Call Trees in production
Collecting call trees yield different types of overhead. Stagemonitor lets you fine tune the impact of it. 

The most obvious overhead is the time and memory it takes to collect the call tree. With the option
[Only report N call trees per minute](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#only-report-n-call-trees-per-minute) you can control the sampling interval of the profiler.

Another type of overhead is the network utilization for the transmission and the disk space to store the request traces. To make the call trees smaller, you can define the [Min execution time (%)](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#min-execution-time-) - a relative threshold for the execution time. If an entry of the tree is faster (and thus probably not interesting) than the threshold, it is excluded from the call tree. Another interesting option is to [Exclude the Call Tree from Elasticsearch reports on x% of the fastest requests](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#exclude-the-call-tree-from-elasticsearch-reports-on-x-of-the-fastest-requests). That way, call trees are only transmitted and stored on requests that are performing poorly in comparison to others of the same type. [This section](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#profiler) summarizes all options regarding the profiler.

```properties
stagemonitor.requestmonitor.onlyCollectNCallTreesPerMinute=10
stagemonitor.profiler.minExecutionTimePercent=2.5
stagemonitor.requestmonitor.elasticsearch.excludeCallTreeFromElasticsearchReportWhenFasterThanXPercentOfRequests=0.8
```
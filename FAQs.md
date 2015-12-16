# Will my application go down if Elasticsearch is unreachable or slow?
Stagemonitor has its own thread pool to send request traces asynchronously to Elasticsearch. This means that if Elasticsearch is slow (e.g. because of a garbage collection) the latency of your application is not affected. Stagemonitor has a bounded queue for the thread pool so if Elasticsearch is down, the queue fills up and rejects further request publishing to elasticsearch without impacting actual request processing. [This](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-core/src/main/java/org/stagemonitor/core/elasticsearch/ElasticsearchClient.java#L54) is the relevant code.

# How can get started with stagemonitor with minimal risk and overhead and which settings should I choose for production, QA and development?
Here is my advice to keep the risk of failure as low as possible
* Start out using stagemonitor in development, use the in browser widget to get a better understanding of where time is spent to fix performance bugs before they reach production.
```properties
stagemonitor.profiler.active = true # default value
stagemonitor.web.widget.enabled=true # default value
```
* If everything runs smoothly, proceed with monitoring your QA environment. Now Elasticsearch comes into play as you’ll want to store and analyze request traces and server metrics. The Kibana Request Analysis dashboard will help you to detect, diagnose and fix application errors and performance issues. You’ll probably want to have the profiler activated to be able to analyze the call tree of particular requests in Kibana.
```properties
stagemonitor.elasticsearch.url=<your-es-url>
```
* Now we’re ready for prime time. To impose the lowest overhead possible, we’ll deactivate the profiler and the reporting of request traces. So we’ll only be able to see performance graphs in the Kibana or Grafana dashboards (http://www.stagemonitor.org/#grafana-dashboards). Stagemonitor now periodically reports metrics to Elasticsearch. The overhead is negligible because only a few timestamps are collected. Stagemonitor uses the metrics (http://metrics.dropwizard.io) library to track the performance of each individual use case/business transaction like 'Search' or 'View Item Detail‘. The metrics library has a very low memory overhead as it just holds a representative sample of about 1000 response times (a double[]) per time to compute the relevant statistics (percentiles, avg, std, mean, ...)
```properties
stagemonitor.web.widget.enabled=false # we don’t want customers to see the widget
stagemonitor.password= <some random string for example an uuid> # activate the widget in production for authorized people
stagemonitor.requestmonitor.reportRequestTracesToElasticsearch=false # coming soon
stagemonitor.reporting.interval.elasticsearch= # Controls how often metrics should be reported. Thus it controls the network and disk space overhead of stagemonitor.
```
* If you also want to collect request traces from production but are not sure how much network and disk space that will consume, you can limit how much is sent to Elasticsearch
```properties
stagemonitor.requestmonitor.onlyReportRequestsWithNameToElasticsearch
# other rate limiting options are coming soon
```

Of course, you can activate other/more features in production or use stagemonitor in production more quickly. This is just the most conservative and risk free approach I could come up with. See [[Configuration Sources]] on how to handle different configurations for different environments.
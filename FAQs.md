# Can I use the in-browser-widget for my RESTful services?
The "problem" with a pure RESTful application is that there are no HTML pages where the in-browser-widget could get injected in. But if you open the `/stagemonitor` URL, the widget gets displayed.

# Will my application go down if Elasticsearch is unreachable or slow?
Stagemonitor has its own thread pool to send request traces asynchronously to Elasticsearch. This means that if Elasticsearch is slow (e.g. because of a garbage collection) the latency of your application is not affected. Stagemonitor has a bounded queue for the thread pool so if Elasticsearch is down, the queue fills up and rejects further request publishing to elasticsearch without impacting actual request processing. [This](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-core/src/main/java/org/stagemonitor/core/elasticsearch/ElasticsearchClient.java#L54) is the relevant code.

# How can get started with stagemonitor with minimal risk and overhead and which settings should I choose for production, QA and development?

See [[How should I configure stagemonitor?]]

# It's not working. What should I do?
See [[Troubleshooting]]
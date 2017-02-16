# It's not working. What should I do?
See [[Troubleshooting]]

# Can I use the in-browser-widget for my RESTful services?
The "problem" with a pure RESTful application is that there are no HTML pages where the in-browser-widget could get injected in. But if you open the `/stagemonitor` URL, the widget is displayed.

# Will my application go down if Elasticsearch is unreachable or slow?
Stagemonitor has its own thread pool to send request traces asynchronously to Elasticsearch. This means that if Elasticsearch is slow (e.g. because of a garbage collection) the latency of your application is not affected. Stagemonitor has a bounded queue for the thread pool so if Elasticsearch is down, the queue fills up and rejects further request publishing to elasticsearch without impacting actual request processing. [This](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-core/src/main/java/org/stagemonitor/core/elasticsearch/ElasticsearchClient.java#L54) is the relevant code.

# How can get started with stagemonitor with minimal risk and overhead and which settings should I choose for production, QA and development?

See [[How should I configure stagemonitor?]]

# Is there a way to configure stagemonitor via `-javaagent`?
TLDR; no, that is not possible. You should get in touch with the developers and to include stagemonitor in the project. They don't even have to use it if they don't want - you can configure stagemonitor so that is only active in production.

The way we see it, stagemonitor's approach is actually more maintainable, user friendly and especially suited for dev-ops organizations. Let's suppose you want do deploy and monitor a spring boot application. The first step is to copy the app.jar to your production server. Then you need to start the application with `java -jar app.jar -javaagent:agent.jar`. But where does the agent.jar come from? You need a separate deploy process for it and you need to make sure to update it on all your hosts when a new version comes out. What if you don't want to immediately use the new version in your production environment but only on your test/staging env? Things start to become more difficult to maintain now.

These exact problems are already solved within the java community by dependency management systems like maven or gradle. Back to your spring boot application. Here you'll have a similar requirement. You first want to test new versions of spring (or any other dependencies) in your test environment to make sure that it does not affect your application. This is exactly how you can manage updates to stagemonitor as well - just update your pom.xml or build.gradle and your application contains the specified version of stagemonitor. Your spring boot app is now truly self-contained: It contains the embedded server and the monitoring code. There is no need for external libraries to be deployed to your severs which makes the deploy process more stream-lined and standardized. It might be a different approach than most operators are used to. Maybe it will be strange for your developers at first as well when operators modify the pom.xml. But if you try out this new approach, you will quickly see the benefits of it.

We also believe that performance is not only something operators should be interested at. There should be a collaboration between devs and ops. This collaboration will be much easier when both are using the same tool.


# Can I get an overview of all available metrics?
You can, if the in browser widget is enabled. Just enter the url `/stagemonitor/metrics`.

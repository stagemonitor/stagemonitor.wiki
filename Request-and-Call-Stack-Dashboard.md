You can use the interactive Requests and Call Stacks Dashboard to search and analyze requests.

To enlarge the pictures on this page, right-click on them and select 'Open pricture in new tab' (Chrome) or 'View image' (Firefox).

# Versions 0.19.0 onwards
To open the Request Analysis dashboard, click on Dashboard - Load Saved Dashboard and select Request Analysis

<img width="360" alt="Open Request Analysis Dashboard" src="https://cloud.githubusercontent.com/assets/2163464/10999483/803869b2-849c-11e5-90c9-47255f02672f.png">

This is what you get:
![request analysis kibana](https://cloud.githubusercontent.com/assets/2163464/11000557/c5ad8df0-84a2-11e5-9029-679ae9943448.png)

Klick on the Graphs to apply filters. Filters can be pinned so they are still active if you select a different dashboard or if you select the Discover tab.

To inspect request traces, go to the Discover tab and select the 'Request Analysis' saved search. Here you can see details for particular requests you are interested in. If you have pinned the filters from the Request Analysis dashboard only those requests are shown which match the criteria.
![request trace kibana](https://cloud.githubusercontent.com/assets/2163464/11000061/d8db8150-849f-11e5-911d-069619c65447.png)


---

# Versions before 0.19.0

# Overview
This is a full screenshot of the Dashboard. After that, each part of the dashboard is explained in detail.
![kibana 3 recent requests_2](https://cloud.githubusercontent.com/assets/2163464/3197742/363606e8-ed4f-11e3-822f-54d17ae614e8.png)

# Query section
![query](https://cloud.githubusercontent.com/assets/2163464/3197827/e3ee36de-ed4f-11e3-99d7-1ff2477fe075.PNG)

The query section uses the powerful [Lucene query syntax](https://lucene.apache.org/core/3_5_0/queryparsersyntax.html). The example is showing a query that selects only the requests handled by the server on host `W104`, that either had an error or their execution time was over 500 ms.

# Status Code Pie Chart
![status codes](https://cloud.githubusercontent.com/assets/2163464/3197843/0063db3e-ed50-11e3-9492-9654f4023758.PNG)

This chart visualizes the distribution of [HTTP status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) of the requests that match the current query. You can click on the pie chart to filter the requests by a particular status code. To undo the filtering, expand the filtering section (it is located under the query section) and deselect the status code filter.

# Bar Charts
![charts](https://cloud.githubusercontent.com/assets/2163464/3197851/13fb4ba0-ed50-11e3-8823-6be4c45e897d.PNG)

The bars represent the different use cases of the monitored application. In this example, there are only two usecases of Spring Petclinic that match the current query: 'Trigger Exception' and 'Init Update Form'. If you hover over a bar, you can see which usecase the bar stands for. You can also narrow down the requests by selecting a bar, just like the Status Code Pie Chart.

# Request Table
![request details table](https://cloud.githubusercontent.com/assets/2163464/3197862/33e0d43a-ed50-11e3-91d1-9d51a4b9ef37.PNG)

The request table shows you details about the Requests that match the current query. You can sort the table by selecting a header. It is also possible to customize, which fields are shown in the header. Just select and deselect them on the left side of the table.

# Request Details
![request details with stacktrace](https://cloud.githubusercontent.com/assets/2163464/3197868/3cf35c96-ed50-11e3-9714-41787d1a2416.PNG)

If you click on a row, that row will expand and you can see more details about the request. Click on the row again to collapse it.

The following table describes the fields of the detail view.

| Field                | Description |
| -------------------- | ----------- |
| @timestamp           | The date and time the request entered the server. |
| application          | The name of the application that handled the request. This value is obtained from the `display-name` of `web.xml`. Alternatively, you can use the [`stagemonitor.applicationName`](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#other-options) property of the `stagemonitor.properties` configuration file. |
| bytesWritten         | The amount of bytes that where written into the HTTP response (the response size). |
| clientIp             | The IP of the client who initiated the HTTP request. |
| cpuTime              | The amount of time in ms it took the CPU to process the request. |
| error                | `true`, if there was an error while processing the request, `false` otherwise. |
| exceptionClass       | The class of the thrown exception. (Only present, if there was a exception) |
| exceptionMessage     | The message of the thrown exception. (Only present, if there was a exception) |
| executionTime        | The time in ms it took to process the request in the server. |
| headers              | The HTTP headers of the request. You can configure, if [headers should be collected](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#options-for-monitoring-requests) and which headers [not to collect](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#security-relevant-options). |
| host                 | The name of the host of the server that handled the request. |
| instance             | The name of the instance of the application that handled the request. The instance name is useful, if you have different environments for the same application (maybe even on the same host). However, it leads to errors if you have a application with the same instance name on the same host. By default, the instance name is the domain name of the server and it is obtained from the first incoming request. You can also choose to set a [fixed instance name](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#other-options). |
| message              | The stack trace of the request. A more detailed description can be found [here](https://github.com/stagemonitor/stagemonitor/wiki/Step-2%3A-Log-Only-Monitoring#logging-of-call-stacks). |
| method               | The [HTTP method](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) of the request. |
| name                 | The name of the usecase e.g. 'Show Category' or 'View Item Details'. |
| parameter            | The [query sting](http://en.wikipedia.org/wiki/Query_string) of the request. You can [obfuscate sensitive parameters](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#security-relevant-options). |
| stackTrace           | The full stack trace of the thrown exception. (Only present, if there was a exception) |
| statusCode           | The [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) of a request. |
| url                  | The requested URL. |
Stagemonitor offers generic dashboards for all sorts of external requests. At the moment only JDBC requests are detected. In the future this will be enhanced so that for example HTTP Requests, Elasticsearch calls etc. are detected.

## External Request Metrics
The metrics dashboard gives you an overview of the response time and throughput of you external requests. You can find detailed documentation about it in the dashboard itself and [here](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-requestmonitor/src/main/resources/grafana/ElasticsearchExternalRequestsDashboardDocumentation.md). For this dashboard to work, stagemonitor does not need to collect the individual requests and their response times but only samples of the key metrics (time series data). This saves disk space - especially if your application performs a lot of external requests.

![grafanaexternalrequests](https://cloud.githubusercontent.com/assets/2163464/15393172/3204b038-1dcc-11e6-82c0-94018e889037.png)

## External Request Analysis
To activate this feature, you have to adjust the configuration option [Only report N external requests per minute to ES](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#only-report-n-external-requests-per-minute-to-es).

The External Requests Kibana dashboard offers the possibility to analyze all external requests, for example to identify slow types of queries, see which types of external requests are executed most frequently and which SQL methods are used most frequently. 

![kibanaexternalrequests](https://cloud.githubusercontent.com/assets/2163464/15393178/3ab42ee8-1dcc-11e6-8e7a-cba6d81cfff3.png)

By clicking on the `Discover External Requests` link on the top left, you can see all the individual SQL statements that match your current selection. You can also search search for terms in the SQL statements.

![kibanadiscoverexternalrequests](https://cloud.githubusercontent.com/assets/2163464/15393175/3684a33e-1dcc-11e6-8ab2-561ee08a5640.png)

To get all external requests of a particular [request trace](https://github.com/stagemonitor/stagemonitor/wiki/Request-Analysis-Dashboard#request-details), just search for `request_id: <id of the request trace you are interested in>`

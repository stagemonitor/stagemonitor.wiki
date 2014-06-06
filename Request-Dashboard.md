The Request Dashboard gives you information about the response time and throughput of your app. You can also use it to identify slow or erroneous requests.

To enlarge the pictures on this page, right-click on them and select 'Open pricture in new tab' (Chrome) or 'View image' (Firefox).

# Screenshot
![request dashboard](https://cloud.githubusercontent.com/assets/2163464/3200110/1cf14602-ed77-11e3-8f6b-67251b8b53a2.PNG)

# Filtering
Additionally, you can select a specific request. That way, the Response Time and the Requests/Minute Graph will only show information about that particular request.

# Response Time
This graph shows the statistical distribution of the request response times.

| Label | Description |
| ----- | ----------- |
| p95   | The 95th [percentile](http://en.wikipedia.org/wiki/Percentile) (slowest 5%) |
| p75   | The 75th [percentile](http://en.wikipedia.org/wiki/Percentile) (slowest 25%) |
| p50   | The [median](http://en.wikipedia.org/wiki/Median) (50% of the response times are below and 50% are above that value) |
| avg   | The average response time |
| min   | The minimum response time |

# Requests/Minute
Shows the normal and failed requests per minute.

# Slowest Requests (Avg)
In this graph you can find out about the requests of your application that have the slowest average response time.

# Slowest Requests (p95%)
In this graph you can find out about the requests of your application that have the slowest worst-case (95th percentile) response time.

# Highest Throughput
This graph displays the requests with the highest throughput.

# Most Errors
This graph displays the requests with the highest error rate.

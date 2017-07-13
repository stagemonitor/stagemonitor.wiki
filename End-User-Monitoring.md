# End User Monitoring

The end user monitoring of stagemonitor allows you to collect data regarding the page load timing observed in the browser of users. We also collect the timing of AJAX-Requests as well as unhandled client-side exceptions, so that you can optimize your JavaScript.

The following graphics serves as reference for the description of the collected timing metrics.
![Page load timing according to w3c navigation timing specification](https://w3c.github.io/navigation-timing/timestamp-diagram.svg)

Under the hood, stagemonitor uses ["weasel" from Instana](https://github.com/instana/weasel).

We distinguish between three span types:
* pageload (timings for the initial visit of a web page)
* js_error (information about unhandled JavaScript errors)
* ajax (timings for XHR)

### Tags for `pageload`

| Span-Tag                    | Description                                                        |
|-----------------------------|--------------------------------------------------------------------|
|`type`                       | Is always set to `pageload` for this tag type                      |
|`span.kind`                  | Is always set to `client` for all client spans                     |
|`<custom metadata>`          | Set custom metadata via JavaScript **(TODO: document how to)**     |
|`timing.unload`              | Duration of "Prompt for unload"                                    |
|`timing.redirect`            | Duration of "Redirect"                                             |
|`timing.app_cache_lookup`    | Duration of "App cache lookup"                                     |
|`timing.dns_lookup`          | Duration of "DNS Lookup"                                           |
|`timing.tcp`                 | Duration of "TCP"                                                  |
|`timing.request`             | Duration of "Request"                                              |
|`timing.response`            | Duration auf "Response"                                            |
|`timing.processing`          | Duration of "Processing"                                           |
|`timing.load`                | Duration of "Load"                                                 |
|`timing.time_to_first_paint` | Time from `startTime` to first paint of the website by the browser |
|`timing.resource`            | Redirect + AppCache + DNS + TCP + Request + Response               |
|`duration`                   | Duration (loadEventStart - fetchStart)                             |

### Tags for `js_error`
| Span-Tag                    | Description                                                        |
|-----------------------------|--------------------------------------------------------------------|
|`type`                       | Is always set to `js_error` for this tag type                      |
|`span.kind`                  | Is always set to `client` for all client spans                     |
|`exception.stack_trace`      | Contains an excerpt of the client stacktrace                       |
|`exception.message`          | Contains an excerpt of the exception message                       |

### Tags for `ajax`
| Span-Tag                    | Description                                                        |
|-----------------------------|--------------------------------------------------------------------|
|`type`                       | Is always set to `ajax` for this tag type                          |
|`http.status`                | The http status code for the xhr request                           |
|`method`                     | The method for this XHR (e.g. POST, GET)                           |
|`xhr.requested_url`          | The target for this XHR                                            |
|`xhr.requested_from`         | Contains the URL of the browser when the XHR was sent              |
|`xhr.async`                  | `true` if the request as asynchronous, `false` otherwise           |
|`duration_ms`                | Duration of the XHR until completion                               |

## EUM-related Configuration keys and own Metadata

** to be done **

## Writing your own `ClientSpanExtension`

** to be done **
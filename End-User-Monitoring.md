# End User Monitoring (EUM)

The end user monitoring (EUM) of stagemonitor allows you to collect data regarding the page load timing observed in the browser of users. We also collect the timing of AJAX-Requests as well as unhandled client-side exceptions, so that you can optimize your JavaScript.

The following graphics serves as reference for the description of the collected timing metrics.
![Page load timing according to w3c navigation timing specification](https://w3c.github.io/navigation-timing/timestamp-diagram.svg)

Under the hood, stagemonitor uses ["weasel" from Instana](https://github.com/instana/weasel).

We distinguish between three span types:
* `pageload` (timings for the initial visit of a web page)
* `js_error` (information about unhandled JavaScript errors)
* `ajax` (timings for XHR)

### Tags for `pageload`

| Span-Tag                    | Description                                                        |
|-----------------------------|--------------------------------------------------------------------|
|`type`                       | Is always set to `pageload` for this tag type                      |
|`span.kind`                  | Is always set to `client` for all client spans                     |
|`<custom metadata>`          | Set custom metadata via JavaScript                                 |
|`timing.unload`              | Duration of "Prompt for unload"                                    |
|`timing.redirect`            | Duration of "Redirect"                                             |
|`timing.app_cache_lookup`    | Duration of "App cache lookup"                                     |
|`timing.dns_lookup`          | Duration of "DNS Lookup"                                           |
|`timing.tcp`                 | Duration of "TCP", excluding a possible TLS handshake              |
|`timing.ssl`                 | Duration of TLS handshake (or 0 if no TLS is used)                 |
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

## Installation
End user monitoring can be used in two ways. You can either embed stagemonitor in the web application and let stagemonitor handle the injection of the tracking script (automatic end user monitoring via injection) or you can run a standalone stagemonitor end user monitoring server and manually include a small snippet in the page you want to monitor, which then loads the tracking script from the standalone server. The latter approach allows you to use the end user monitoring feature of stagemonitor in static webpages or non-java based web applications.

### Option 1: Automatic End User Monitoring via automatic injection

1. Set the configuration option `stagemonitor.reporting.elasticsearch.url`
2. Add a dependency on `stagemonitor-web-servlet`
3. Enable the configuration option `stagemonitor.eum.enabled`
4. Load the monitored page and verify that the browser loads `stagemonitor/public/eum.js`
5. Open Kibana and look for documents in `stagemonitor-spans-*` with the types `pageload`, `ajax` or `js_error` 
6. Thats it. [If you have any problems or questions contact us](https://github.com/stagemonitor/stagemonitor/wiki/Troubleshooting)

### Option 2: Manual End User Monitoring via the standalone server

For the stagemonitor standalone server, you have two choices:
1. [Use a prebuilt war (download here)](http://mvnrepository.com/artifact/org.stagemonitor/stagemonitor-eum-server)
2. Build it yourself (only if you program your own plugins, in most cases not necessary)

After you have either built the war or downloaded a prebuilt one, you can now proceed:

1. Deploy the war in a server (or execute it directly with `java -jar stagemonitor-eum-server-$VERSION.war`). [Configure `stagemonitor.reporting.elasticsearch.url` via one of the configuration sources](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Sources)
2. Include the following snippet **inside the `<head>` tag** in the page that you want to monitor (do not forget to replace `$EUM_SERVER_URL_HERE$`!)
```html
<script type='text/javascript'>
  (function(i,s,o,g,r,a,m) {
    i['EumObject']=r;
    i[r]=i[r] || function() {
      (i[r].q=i[r].q||[]).push(arguments)
    }
      ,i[r].l=1*new Date();
    a=s.createElement(o),
    m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','$EUM_SERVER_URL_HERE$/stagemonitor/public/eum.js','ineum');
  
  ineum('reportingUrl', '$EUM_SERVER_URL_HERE$/stagemonitor/public/eum');
</script>
```
3. Load the monitored page and verify that the browser loads `stagemonitor/public/eum.js`
4. Open Kibana and look for documents in `stagemonitor-spans-*` with the types `pageload`, `ajax` or `js_error` 
5. Thats it. [If you have any problems or questions contact us](https://github.com/stagemonitor/stagemonitor/wiki/Troubleshooting)

## Own Metadata
You can track own metadata. All you have to do is call `ineum('meta', '$METADATA_NAME_HERE', '$METADATA_VALUE_HERE')` below the tracking script tag with your own values for the placeholder and whitelist this meta data. To do that, use `$METADATA_NAME_HERE: string` for `stagemonitor.eum.whitelistedClientSpanTags`. You can use `boolean` and `number` as well. Seperate different metadata definitions with a comma, e.g. `logged_in: boolean, age: number, name: string`. `string` can optionally have an optional length parameter, e.g. `string(1000)` to supply a maximum length. The default maximum length if you do not supply one is `255`.

## Writing your own `ClientSpanExtension`

`ClientSpanExtension` allows you to combine the metadata tracking script with the metadata definition programmatically. All you have to do is to inherit from `ClientSpanExtension` and supply a provider-configuration file in `META-INF/services/org.stagemonitor.web.servlet.eum.ClientSpanExtension`.

A plugin may look like this:

Content of `META-INF/services/org.stagemonitor.web.servlet.eum.ClientSpanExtension`:
```
org.stagemonitor.web.servlet.eum.SampleClientSpanExtension
```

Content of `SampleClientSpanExtension.java`:
```java
public class SampleClientSpanExtension extends ClientSpanExtension {
	@Override
	public String getClientTraceExtensionScript() {
		// the script to collect metadata
		return "var eum = window.EumObject; (window[eum])('meta', 'sample_span_extension', 'sample_value');";
	}

	@Override
	public Map<String, ClientSpanMetadataDefinition> getWhitelistedTags() {
		// the metadata definition according to "stagemonitor.eum.whitelistedClientSpanTags"
		return singletonMap("sample_span_extension", new ClientSpanMetadataDefinition(TYPE_STRING));
	}
}
```
For a example of this setup guide, check out the commits of our fork of the famous Spring petclinic [here](https://github.com/stagemonitor/spring-petclinic/commits/master)

# Step 1: Prerequisites
[[https://github.com/stagemonitor/spring-petclinic/commit/d7a2407060fc7bd42be74faf4a1a94c30f43c62f]]

## Dependencies
### Gradle
```
repositories {
	...
	maven { url 'https://raw.githubusercontent.com/stagemonitor/mvn-repo/master' }
	...
}
...
dependencies {
	...
	compile 'org.stagemonitor:stagemonitor-starter-web:<version>'
	...
}
```
### Maven
```
<project>
  ...
  <repositories>
    <repository>
      <id>stagemonitor</id>
      <name>Stagemonitor</name>
      <url>https://raw.githubusercontent.com/stagemonitor/mvn-repo/master</url>      
    </repository>
  </repositories>
  ...
  <dependencies>
    <dependency>
      <groupId>org.stagemonitor</groupId>
      <artifactId>stagemonitor-starter-web</artifactId>
      <version>...</version>
    </dependency>
    ...
  <dependencies>
  ...
</project>
```

Check [[https://github.com/stagemonitor/mvn-repo/tree/master/org/stagemonitor/stagemonitor-core]] for the latest version.

If you are using Spring-MVC, use the dependency `compile 'org.stagemonitor:stagemonitor-starter-spring-web:<version>'`. The advantage is, that all URLs that end at the same Spring MVC controller method are grouped together and are given a descriptive name that derives from the method name. Example:

![gouped requests](https://cloud.githubusercontent.com/assets/2163464/2986962/5686534c-dc49-11e3-95c8-47198bb6411c.png)

Otherwise, the request name will be the same as the URL. However, you can use regular expressions to map a descriptive name to group of URLs without Spring MVC. See [Configuration](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#other-options) for more information.

Also make sure, that you have the appropriate slf4j binding in your classpath. For example, if you are using `log4j` for your logging, check if you have `org.slf4j:slf4j-log4j12:1.7.7` in your classpath. Otherwise you won't be able to see logs from stagemonitor.

## Edit `web.xml`
```
<filter>
	<filter-name>performanceMonitorFilter</filter-name>
	<filter-class>org.stagemonitor.collector.web.monitor.filter.HttpExecutionContextMonitorFiler</filter-class>
	<init-param>
		<param-name>exclude</param-name>
		<param-value>resources, webjars</param-value>
	</init-param>
</filter>
<filter-mapping>
	<filter-name>performanceMonitorFilter</filter-name>
	<servlet-name>petclinic</servlet-name>
</filter-mapping>
```

If you have the `stagemonitor-starter-spring-web` dependency, use the following filter-class.
```
<filter-class>org.stagemonitor.collector.web.monitor.filter.SpringHttpExecutionContextMonitorFiler</filter-class>
```

## Create stagemonitor configuration file
This step is optional for getting started, but as soon as you want to customize stagemonitor's behavior, you will need this.

Please do read the [Security relevant configuration options](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#security-relevant-options)!

To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application. All configuration options are listed [here](https://github.com/stagemonitor/stagemonitor/wiki/Configuration).
For now, you don't have to add anything.

If you want different configuration for different environments, check out the [Environment specific configuration](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#environment-specific-configuration) guide of the configuration section.

# Step 2: Log-Only-Monitoring
[[https://github.com/stagemonitor/spring-petclinic/commit/307168d3a4b296d8b2df3313c8a3e3bf7676b15c]]

## Logging of Metrics
You are already set up for log-only-monitoring. You will see cyclic metric reports in your log (after issuing the first request). If you want to adjust the frequency, you can do so with the configuration key [`stagemonitor.reporting.interval.console`](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#reporting-options).

This is a example output:
```
INFO  metrics - Metrics ========================================================================

-- Gauges ----------------------------------------------------------------------
name                                     | value
                   jvm.cpu.process.usage | 0.8886359
               jvm.gc.PS-MarkSweep.count | 1
                jvm.gc.PS-MarkSweep.time | 517
                jvm.gc.PS-Scavenge.count | 17
                 jvm.gc.PS-Scavenge.time | 574
               jvm.memory.heap.committed | 816775168
                    jvm.memory.heap.init | 133013888
                     jvm.memory.heap.max | 1892155392
                   jvm.memory.heap.usage | 0.38489263782411376
                    jvm.memory.heap.used | 728276680
           jvm.memory.non-heap.committed | 91553792
                jvm.memory.non-heap.init | 24313856
                 jvm.memory.non-heap.max | 136314880
               jvm.memory.non-heap.usage | 0.5411323547363281
                jvm.memory.non-heap.used | 73764392
       jvm.memory.pools.Code-Cache.usage | 0.13135147094726562
    jvm.memory.pools.PS-Eden-Space.usage | 0.9295486987837209
       jvm.memory.pools.PS-Old-Gen.usage | 0.07740676723447458
      jvm.memory.pools.PS-Perm-Gen.usage | 0.7810040915884623
jvm.memory.pools.PS-Survivor-Space.usage | 0.9987394589196117
              jvm.memory.total.committed | 908328960
                   jvm.memory.total.init | 157327744
                    jvm.memory.total.max | 2028470272
                   jvm.memory.total.used | 802041072
                            os.cpu.count | 4

-- Counters --------------------------------------------------------------------
name                                                        | count
       jdbc.getconnection.jdbc:hsqldb:mem:petclinic-SA.time | 1157
      jdbc.getconnection.jdbc:hsqldb:mem:petclinic-SA.count | 3
                                     request.statuscode.200 | 2
                                               web.sessions | 1

-- Timers ----------------------------------------------------------------------
name                       | count     | mean      | min       | max       | stddev    | p50       | p75       | p95       | p98       | p99       | p999      | mean_rate | m1_rate   | m5_rate   | m15_rate  | rate_unit     | duration_unit
     request.Show Vet List |         1 |  1.854,96 |  1.854,96 |  1.854,96 |      0,00 |  1.854,96 |  1.854,96 |  1.854,96 |  1.854,96 |  1.854,96 |  1.854,96 |      4,12 |     11,04 |     11,80 |     11,93 | minute        | milliseconds
    request.Init Find Form |         1 |    575,30 |    575,30 |    575,30 |      0,00 |    575,30 |    575,30 |    575,30 |    575,30 |    575,30 |    575,30 |      3,46 |     10,16 |     11,61 |     11,87 | minute        | milliseconds
```
## Logging of call stacks
To be able to see call stack (a.k.a. call trees) you have to activate the profiler.

This is a example output:
```
########## PerformanceStats ##########
GET /owners/find.html (200)
id:     db41a3b6-d061-477b-b9d6-7eb811f7cb0a
name:   Init Find Form
connection: keep-alive
accept-language: de-DE,de;q=0.8,en-US;q=0.6,en;q=0.4
host: localhost:8880
accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
user-agent: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/34.0.1847.131 Safari/537.36
accept-encoding: gzip,deflate,sdch
referer: http://localhost:8880/
--------------------------------------------------------------------------
Selftime (ms)              Total (ms)                 Method signature
--------------------------------------------------------------------------
000000.58  000% ░░░░░░░░░░ 000498.67  100% ██████████ total
000092.00  018% █▓░░░░░░░░ 000498.10  100% █████████▓  └── void org.springframework.web.servlet.FrameworkServlet.service(HttpServletRequest, HttpServletResponse)
000000.28  000% ░░░░░░░░░░ 000000.28  000% ░░░░░░░░░░     ├── String org.springframework.samples.petclinic.web.OwnerController.initFindForm(Map)
000002.55  001% ░░░░░░░░░░ 000002.55  001% ░░░░░░░░░░     ├── View org.springframework.web.servlet.view.ContentNegotiatingViewResolver.resolveViewName(String, Locale)
000403.27  081% ████████░░ 000403.27  081% ████████░░     └── void org.springframework.web.servlet.view.AbstractView.render(Map, HttpServletRequest, HttpServletResponse)
Printing stats took 2 ms
######################################
```
At the top, there is information about the HTTP request including URL, status code and headers. After that, a call stack is printed. A call stack is the hierarchy of method calls in a particular request. Each line of the call stack consists of the `Selftime`, the `Total` time and the `Method Signature`.
 * The `Selftime` is the execution time of a method excluding the time of methods it calls.
 * The `Total` time of a method is the total time between the start and the end of the call.

The values are presented in three different ways: 
 * absolute time in ms `000403.27`
 * relative time in percent `081%`
 * relative time visualized as a progress bar to quickly identify hot spots ████████░░   

The [profiler settings](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#profiler-options) can impact performance, so it's advisable to check out the available configuration settings that can be used to tune the profiler for your specific needs.

### Create aop.xml
The first step is to create `META-INF/aop.xml` under `src/main/resources` or simmilar.
```
<!DOCTYPE aspectj PUBLIC
		"-//AspectJ//DTD//EN" "http://www.eclipse.org/aspectj/dtd/aspectj.dtd">
<aspectj>
	<weaver options="-verbose">
		<exclude within="com.sun.proxy..*" />
	</weaver>

	<aspects>
		<concrete-aspect name="profiler"
						 extends="org.stagemonitor.collector.profiler.ProfilingAspect">
			<pointcut name="methodsToProfile" expression="execution(* org.springframework.samples.petclinic..*(..)) 
			&amp;&amp; !within(org.springframework.samples.petclinic.model..*)"/>
		</concrete-aspect>
		<aspect name="org.stagemonitor.collector.jdbc.ConnectionMonitorAspect"/>
	</aspects>
</aspectj>
```

If you have the `stagemonitor-starter-spring-web` dependency, use this snippet:
```
<!DOCTYPE aspectj PUBLIC
        "-//AspectJ//DTD//EN" "http://www.eclipse.org/aspectj/dtd/aspectj.dtd">
<aspectj>
    <weaver options="-verbose">
		<exclude within="com.sun.proxy..*" />
    </weaver>

    <aspects>
        <concrete-aspect name="profiler"
                         extends="org.stagemonitor.collector.profiler.SpringProfilingAspect">
            <pointcut name="projectPointcut" expression="execution(* org.springframework.samples.petclinic..*(..))
            &amp;&amp; !within(org.springframework.samples.petclinic.model..*)"/>
        </concrete-aspect>
        <aspect name="org.stagemonitor.collector.jdbc.ConnectionMonitorAspect"/>
    </aspects>
</aspectj>
```
The advantage is, that calls to servlets, Spring view rendering and view resolving are also profiled.

In the tag `<pointcut name="projectPointcut" expression="..."/>` you have to specify a [AspectJ pointcut](http://www.eclipse.org/aspectj/doc/next/progguide/semantics-pointcuts.html) that tells stagemonitor which methods of your project should be profiled. The more methods you want to profile, the higher the overhead. So try to filter out uninteresting parts of your application like POJOs with simple getters and setters. In the above example, all methods in the package `org.springframework.samples.petclinic` (including subpackages), but not in the package `org.springframework.samples.petclinic.model` will be profiled.

### Set `-javaagent` JVM option
The second step is to add a `-javaagent:/path/to/aspectjweaver-<version>.jar` JVM option. The AspectJ weaver version has to match the version of AspectJ used in the particular stagemonitor version you are using. In other words, check [[https://github.com/stagemonitor/mvn-repo/blob/master/org/stagemonitor/stagemonitor-aspectj/[version]/stagemonitor-aspectj-[version].pom]] for the aspectj version and download the AspectJ weaver with the same version [here](http://www.eclipse.org/aspectj/downloads.php).

If you are using tomcat, you can add the flag in `setenv.sh` like this:
```
...
CATALINA_OPTS="$CATALINA_OPTS -javaagent:/path/to/aspectjweaver-<version>.jar"
...
```

# Step 3: Requests and Call Stacks Dashboard
[[https://github.com/stagemonitor/spring-petclinic/commit/9ccd589ed5544be2d858eb422d7f2c147b5469b0]]

The log based approach is good for getting started, but don't we all love dashboards?

Stagemonitor integrates perfectly with [elasticsearch](http://www.elasticsearch.org/) and [Kibana](http://www.elasticsearch.org/overview/kibana/) to search and display request information and call stacks.
![recentrequests](https://cloud.githubusercontent.com/assets/2163464/2873213/08c4f504-d399-11e3-99d0-d68bbbf15e18.png)
![requestdetails](https://cloud.githubusercontent.com/assets/2163464/2873205/7e24947c-d398-11e3-966b-44bf2468505a.png)

At first, you have to download and setup [elasticsearch](http://www.elasticsearch.org/overview/elkdownloads/) and [Kibana](http://www.elasticsearch.org/overview/kibana/installation/). For Kibana you'll need a webserver. The quick and dirty way is to copy the Kibana files to `<elasticsearch dir>/plugins/kibana/_site`. That way you can access Kibana under `http://localhost:9200/_plugin/kibana` if you have started elasticsearch.

Add the following line in `stagemonitor.properties`:
```
stagemonitor.elasticsearch.url = <elastic search url (probably http://localhost:9200)>
```
Restart your server and you should be able to open the automatically added Request dashboard in Kibana.

# Step 4: Metrics Dashboard
[[https://github.com/stagemonitor/spring-petclinic/commit/a7caa4d38ee10468a313747ff9de0814a9bb6178]]

We want moar dashboards and graphs!

The first step is to install the timeseries database [Graphite](http://graphite.readthedocs.org/en/latest/install.html) and the Graphite dashboard [Grafana](http://grafana.org/docs/). For Grafana you can use the same trick as with Kibana and place its contents under `<elasticsearch dir>/plugins/grafana/_site` to be able to access it under `http://localhost:9200/_plugin/grafana`.

The second step is to add `stagemonitor.reporting.graphite.hostName=subdomain.your-graphite-host.tld` to `stagemonitor.properties` (just the host name, not prefixed with http://).

You should now be able to open the preconfigured dashboards in Kibana, for example the Request Dashboard:
![request_monitoring](https://cloud.githubusercontent.com/assets/2163464/2939553/a10bd0e8-d94e-11e3-9cd4-5ef34c5ed825.png)

# Step 5: Provide feedback
 * If you encounter any issues or questions, please create a ticket [here](https://github.com/stagemonitor/stagemonitor/issues)
 * If you like this project, we would be very thankful if you blog or tweet about it!
 * If you want to contribute, just issue a pull request.
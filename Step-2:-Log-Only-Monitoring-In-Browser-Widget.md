# Logging of Metrics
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
# Logging of call stacks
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

# Create aop.xml
The first step is to create `META-INF/aop.xml` under `src/main/resources` or simmilar.
```
<!DOCTYPE aspectj PUBLIC
		"-//AspectJ//DTD//EN" "http://www.eclipse.org/aspectj/dtd/aspectj.dtd">
<aspectj>
	<weaver options="-Xlint:ignore">
		<!-- exclude generated proxies -->
		<exclude within="*..*CGLIB*" />
		<exclude within="*..*$$*" />
		<exclude within="*..access$*" />
		<exclude within="com.sun.proxy..*" />
	</weaver>

	<aspects>
		<concrete-aspect name="profiler"
						 extends="org.stagemonitor.requestmonitor.profiler.ProfilingAspect">
			<pointcut name="methodsToProfile" expression="execution(* org.springframework.samples.petclinic..*(..)) 
			AND !within(org.springframework.samples.petclinic.model..*)"/>
		</concrete-aspect>
		<aspect name="org.stagemonitor.jdbc.ConnectionMonitorAspect"/>
	</aspects>
</aspectj>
```

If you have the `stagemonitor-spring-mvc` dependency, use this snippet:
```
<!DOCTYPE aspectj PUBLIC
        "-//AspectJ//DTD//EN" "http://www.eclipse.org/aspectj/dtd/aspectj.dtd">
<aspectj>
    <weaver options="-Xlint:ignore">
		<!-- exclude generated proxies -->
		<exclude within="*..*CGLIB*" />
		<exclude within="*..*$$*" />
		<exclude within="*..access$*" />
		<exclude within="com.sun.proxy..*" />
	</weaver>

    <aspects>
        <concrete-aspect name="profiler"
                         extends="org.stagemonitor.requestmonitor.profiler.SpringProfilingAspect">
            <pointcut name="projectPointcut" expression="execution(* org.springframework.samples.petclinic..*(..))
            AND !within(org.springframework.samples.petclinic.model..*)"/>
        </concrete-aspect>
        <aspect name="org.stagemonitor.jdbc.ConnectionMonitorAspect"/>
    </aspects>
</aspectj>
```
The advantage is, that calls to servlets, Spring view rendering and view resolving are also profiled.

## Edit `aop.xml`
In the tag `<pointcut name="projectPointcut" expression="..."/>` or `<pointcut name="methodsToProfile " expression="..."/>`respectively, you have to specify a [AspectJ pointcut](http://www.eclipse.org/aspectj/doc/next/progguide/semantics-pointcuts.html) that tells stagemonitor which methods of your project should be profiled. The more methods you want to profile, the higher the overhead. So try to filter out uninteresting parts of your application like POJOs with simple getters and setters. In the above example, all methods in the package `org.springframework.samples.petclinic` (including subpackages), but not in the package `org.springframework.samples.petclinic.model` will be profiled.

# Set `-javaagent` JVM option
The second step is to add a `-javaagent:/path/to/aspectjweaver-<version>.jar` JVM option. The AspectJ weaver version has to match the version of AspectJ used in the particular stagemonitor version you are using. In other words, check [[https://github.com/stagemonitor/mvn-repo/blob/master/org/stagemonitor/stagemonitor-aspectj/[version]/stagemonitor-aspectj-[version].pom]] for the aspectj version and download the AspectJ weaver with the same version [here](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.aspectj%22%20AND%20a%3A%22aspectjweaver%22).

If you are using tomcat, you can add the flag in `setenv.sh` like this:
```
...
CATALINA_OPTS="$CATALINA_OPTS -javaagent:/path/to/aspectjweaver-<version>.jar"
...
```

If you are on windows, add this to `setenv.bat`:
```
...
set CATALINA_OPTS=%CATALINA_OPTS% -javaagent:path\to\aspectjweaver-<version>.jar
...
```

If you are using JBoss and encounter a Log Manager exception, see [this post](http://stackoverflow.com/questions/10698631/has-anyone-run-aspectj-with-jboss-as-7-1-1-final) at stackoverflow.

# In Browser Widget
If you are monitoring a web application (with servlet api >= 3) you can enable the in browser stagemonitor widget, by setting the config key `stagemonitor.web.widget.enabled` to `true`

***

Continue with [Step 3: Requests and Call Stacks Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Requests-and-Call-Stacks-Dashboard)
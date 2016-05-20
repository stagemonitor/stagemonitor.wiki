# Declarative (Annotation-Based)

Stagemonitor supports the annotations defined in [metrics-annotation](https://github.com/dropwizard/metrics/tree/v3.0.2/metrics-annotation/src/main/java/com/codahale/metrics/annotation) by instrumenting your code.

## `@Timed`
Annotating a method with [@Timed](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/Timed.java) will create a timer for that method, that is automatically updated every time, the method is executed.

Stagemonitor also automatically creates timers for the following async call annotations:

```
org.springframework.scheduling.annotation.Async
org.springframework.scheduling.annotation.Scheduled
org.springframework.scheduling.annotation.Schedules
javax.ejb.Asynchronous
javax.ejb.Schedule
```

## `@Metered`
Annotating a method with [@Metered](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/Metered.java) will create a meter for that method, that will keep track of the execution rate (or throughput) and execution count of the method.

## `@ExceptionMetered`
Annotating a method with [@ExceptionMetered](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/ExceptionMetered.java) will create a meter for that method, that will keep track of the rate (or throughput) and execution count of thrown exceptions by the method.

## `@Gauge`
You can mark no-arg methods that have a return type with the @Gauge annotation. A gauge will be created which uses the annotated method's return value as its value. For that to work, you need to annotate the class with `@MonitorGauges`.
Example: 
```
@MonitorGauges
public class Queue {
    @Gauge(name = "queueSize")
    public int getQueueSize() {
        return queue.size;
    }
}
```

# Programmatic
Use the following snippet to get a reference to the `MetricRegistry`

```java
Metric2Registry registry = StageMonitor.getMetric2Registry();
registry.timer(name("api_request_duration").tag("stage", requestName).build()).update(duration, NANOSECONDS)
```

Refer to the [metrics documentation](https://dropwizard.github.io/metrics/3.1.0/manual/core/) on how to add Gauges, Counters, Histograms, Meters, and Timers.


# Display the metrics
Stagemonitor already contains a preconfigured "Custom Metrics" dashboard that contains all metrics created by the annotations.
This dashboard can also be customized or you could create a completely custom one.

# Best Practices
The Prometheus documentation includes useful best practices about [what to measure](https://prometheus.io/docs/practices/instrumentation/) and how to name [metrics](https://prometheus.io/docs/practices/naming/).
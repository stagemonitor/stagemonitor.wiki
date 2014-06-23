# Declarative (Annotation-Based)

Stagemonitor supports the annotations defined in [metrics-annotation](https://github.com/dropwizard/metrics/tree/v3.0.2/metrics-annotation/src/main/java/com/codahale/metrics/annotation) by providing appropriate AspectJ Aspects.

## `@Timed`
Annotating a method with [@Timed](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/Timed.java) will create a timer for that method, that is automatically updated every time, the method is executed.

## `@Metered`
Annotating a method with [@Metered](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/Metered.java) will create a meter for that method, that will keep track of the execution rate (or throughput) and execution count of the method.

## `@ExceptionMetered`
Annotating a method with [@ExceptionMetered](https://github.com/dropwizard/metrics/blob/master/metrics-annotation/src/main/java/com/codahale/metrics/annotation/ExceptionMetered.java) will create a meter for that method, that will keep track of the rate (or throughput) and execution count of thrown exceptions by the method.

## `@Gauge`

# Programmatic
Use the following snippet to get a reference to the `MetricRegistry`

```
MetricRegistry registry = StageMonitor.getMetricRegistry();
```

Refer to the [metrics documentation](http://metrics.codahale.com/manual/core/) on how to add Gauges, Counters, Histograms, Meters, and Timers.
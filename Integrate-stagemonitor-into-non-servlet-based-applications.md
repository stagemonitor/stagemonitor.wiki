# Dependencies
You can follow the normal integration guide and use the `stagemonitor-requestmonitor` plugin instead of `stagemonitor-web`. You may also want to add additional plugins like `stagemonitor-jdbc`, `stagemonitor-jvm`, `stagemonitor-os` and others.

# Initialize stagemonitor
The first thing is to make sure stagemonitor's ClassFileTransformer gets initialized.

Just call `Stagemonitor.init()` as early as possible in the lifecycle of your application. Ideally call it in the first line of your `main` method. The earlier stagemonitor is initialized the less files have to be retransformend, which is a expensive operation.

# Shut down stagemonitor
Stagemonitor relies on `Stagemonitor.shutDown()` to be called when the application is undeployed or stopped.

When you are monitoring an EJB based server, you can use this bean to properly shut down stagemonitor:

```java
import javax.annotation.PreDestroy;
import javax.ejb.Singleton;
import javax.ejb.Startup;

import org.stagemonitor.core.Stagemonitor;

@Singleton
@Startup
public class ShutDownStagemonitorOnPreDestroy {	
	@PreDestroy
	public void shutDownStagemonitor() {
		Stagemonitor.shutDown();
	}
}

```

# Monitor your methods

## Remote EJB calls
Remote EJB calls are automatically detected and monitored by the `stagemonitor-requestmonitor` plugin.

## Declaratively
Annotate the entry points of your application with `@MonitorRequests`. The request will be named after the name of the method.

```
@MonitorRequests
public Object myEntryPoint(String arg1, Integer arg2) {
    doWork();
}
````

## Programatically

```
private static final RequestMonitor requestMonitor = configuration.getRequestMonitor();

public Object myEntryPoint(String arg1, Integer arg2) {
    try {
        requestMonitor.monitorStart(new org.stagemonitor.requestmonitor.MonitoredMethodRequest("MyMethod.myEntryPoint()", null, arg1, arg2));
        doWork();
    } catch (Exception e) {
        requestMonitor.recordException(e);
    } finally {
        requestMonitor.monitorStop();
    }
}
````

# Example Project
https://github.com/felixbarny/stagemonitor-standalone-test
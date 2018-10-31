# Dependencies
## stagemonitor
This section uses the [VERSION] placeholder to refer to the latest version: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-core)

### Gradle
```gradle
dependencies {
	...
	compile 'org.stagemonitor:stagemonitor-web-servlet:[VERSION]'
	...
}
```
### Maven
```xml
<project>
  ...
  <dependencies>
    ...
    <dependency>
      <groupId>org.stagemonitor</groupId>
      <artifactId>stagemonitor-web-servlet</artifactId>
      <version>[VERSION]</version>
    </dependency>
    ...
  <dependencies>
  ...
</project>
```

### No dependency management
If you are not using maven or gradle, this project helps you to get all necessary dependencies: https://github.com/felixbarny/stagemonitor-get-all-libs

### Install stagemonitor without modifying the application
Use this method if you are a ops guy and you don't want to require your devs to integrate stagemonitor into the application.

 * Get all necessary dependencies via https://github.com/felixbarny/stagemonitor-get-all-libs
 * Unpack the war file of the application you want to monitor. `my-app.war -> my-app/` `unzip my-app.war -d my-app`
 * Add the dependencies in `my-app/WEB-INF/lib`
 * Instead of configuring stagemonitor with a `stagemonitor.properties` file, use the other available [[Configuration Options]] like Java system properties or environment variables.
 * Deploy the application. For example with tomcat, copy your `my-app` folder to `$CATALINA_HOME/webapps/`.

## slf4j binding
Also make sure, that you have the appropriate [slf4j binding](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.slf4j%22) in your classpath. For example, if you are using `log4j 1.2` for your logging, check if you have [`slf4j-log4j12`](http://search.maven.org/#artifactdetails%7Corg.slf4j%7Cslf4j-log4j12%7C1.7.7%7Cjar) in your classpath. Otherwise you won't be able to see logs from stagemonitor. 

## servlet-api
stagemonitor-web-servlet requires at least servlet-api 3.0.

# Include Optional Plugins
Stagemonitor is plug-in based agent and not all plugins are included by default. For example, if you want to get metrics from the host, ehcache or logging, you have to include another dependency. [Here](http://search.maven.org/#search%7Cga%7C1%7Corg.stagemonitor) is a complete list of all plugins.

Make sure not to match different versions of the plug-ins like `stagemonitor-core:0.30.1` and `stagemonitor-web-servlet:0.29.0` Note that the following plugins are discontinued:
* `stagemonitor-requestmonitor` (renamed to `stagemonitor-tracing`)
* `stagemonitor-web` (renamed to `stagemonitor-web-servlet`)
* `stagemonitor-spring-mvc` (now included in `stagemonitor-web-servlet`) 
* `stagemonitor-javaagent`

# Installing the agent
Stagemonitor uses bytecode manipulation to instrument certain classes. In order to do so, a java agent has to be attached. In case your application runs on a JDK or JRE 9+, stagemonitor uses [runtime attachment](https://docs.oracle.com/javase/8/docs/jdk/api/attach/spec/com/sun/tools/attach/VirtualMachine.html#loadAgent-java.lang.String-) to install the agent. That means you don't have to do anything as stagemonitor can take care of it. However, if you want to use stagemonitor with a JRE < 9, you have to add the following command line argument to the start of the JVM: `-javaagent:/path/to/byte-buddy-agent-<version>.jar`. It's highly recommended to use the same byte buddy agent version as specified in the `pom.xml` file of [`stagemonitor-core`](https://maven-badges.herokuapp.com/maven-central/org.stagemonitor/stagemonitor-core).

# Create stagemonitor configuration file

To configure stagemonitor, create a `stagemonitor.properties` file at `src/main/resources`. If you are not using a maven-style project layout just make sure that the file is located at the root of the classpath. In the end it has to be under `WEB-INF/classes`, if you have a web application.

All configuration options are listed [here](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options).
```properties
# The name of the application.
# It is highly recommended to set this to a short and descriptive name of you application (default is "My Application".
# The dashboards provide a filter for the application name.
stagemonitor.applicationName=My Application

# The instance or stage of your application. For example prod, test, test1, dev.
# It's important to set this to a useful value because the dashboards provide filters for the instance.
stagemonitor.instanceName=dev

# To tell the profiler which packages to instrument
stagemonitor.instrument.include=org.example.app
```

Replace `org.example.app` with the package name of your application.

If you want different configuration for different environments, check out the [Environment specific configuration](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#environment-specific-configuration) guide of the configuration section.

Please do read the [configuration options](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options) tagged with `security-relevant` before using stagemonitor in production!

# Embedded Servlet Containers
Most embedded servlet containers require manual initialization because they typically disable class path scanning to increase startup times.

You should always initialize stagemonitor preferably in the first line of your main method:

```java
public static void main(String[] args) {
    Stagemonitor.init();
    ...
}
```

## Spring Boot

### Spring Boot 2+
You have to include this component until stagemonitor supports this Spring Boot version it natively.
```java
@Component
public static class StagemonitorInitializer implements ServletContextInitializer {

    @Override
    public void onStartup(ServletContext servletContext) throws ServletException {
        // necessary for spring boot 2.0.0 until stagemonitor supports it natively
        ServletContainerInitializerUtil.registerStagemonitorServletContainerInitializers(servletContext);
    }
}
```

### Spring Boot 1.4+
You don't have to do anything besides calling `Stagemonitor.init()`. `SpringBootWebPluginInitializer` will take care of the rest.

### Spring Boot < 1.4
If you are using spring boot and are not creating a war that is deployed on a servlet container, you need to add a little workaround:

 * First, implement the `EmbeddedServletContainerCustomizer` interface
 * Override the `customize` method as shown below

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) throws Exception {
        Stagemonitor.init();
        SpringApplication.run(Application.class, args);
    }

    // only necessary for Spring Boot versions < 1.4
    @Component
    public static class StagemonitorEnabler implements EmbeddedServletContainerCustomizer {
        @Override
        public void customize(ConfigurableEmbeddedServletContainer container) {
            container.addInitializers(new ServletContextInitializer() {
                @Override
                public void onStartup(ServletContext servletContext) throws ServletException {
                   ServletContainerInitializerUtil.registerStagemonitorServletContainerInitializers(servletContext);
                }
            });
        }
    }
}
```

## Jetty/Dropwizard

Add the following life cycle listener:
```java
environment.getApplicationContext().getServletHandler().addLifeCycleListener(new AbstractLifeCycle.AbstractLifeCycleListener() {
            @Override
            public void lifeCycleStarting(LifeCycle event) {
                new ServletContainerInitializerUtil.registerStagemonitorServletContainerInitializers(environment.getApplicationContext().getServletContext());
            }
        });
```

## Undertow:

Automatic monitoring of requests and injecting the in browser widget is only supported when using undertow as a servlet container.

```java
  static Function<DeploymentInfo, DeploymentInfo> addStagemonitor() {
    return (deploymentInfo) -> deploymentInfo.addServletContainerInitalizer(
        new ServletContainerInitializerInfo(
            MainStagemonitorServletContainerInitializer.class ,
            new ImmediateInstanceFactory<ServletContainerInitializer>(new MainStagemonitorServletContainerInitializer()) ,
            Collections.emptySet()
        ));
  }
```

# In Browser Widget
If you are monitoring a web application (with servlet api >= 3) the in browser stagemonitor widget is automatically injected in your site.
You don't have to configure anything else! Just click on the stagemonitor button visible on the right bottom corner of your application to open the widget.
Note: In case you have a REST or similar web application with no UI, then the widget is available http://host:ip/app-context/stagemonitor for e.g. http://localhost:8080/petclinic/stagemonitor

![In Browser Widget](https://cloud.githubusercontent.com/assets/2163464/7430402/f34c8722-f012-11e4-93c9-93a31e974787.png)

***
If only want to use stagemonitor for development, you are done. Congratulations!

Continue with [[Step 2: Request Analysis Dashboard]]
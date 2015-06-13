# Dependencies
## stagemonitor
This section uses the [VERSION] placeholder to refer to the latest version. Check [[https://github.com/stagemonitor/stagemonitor/releases]] for the latest version.

### Gradle
```
dependencies {
	...
	compile 'org.stagemonitor:stagemonitor-web:[VERSION]'
	...
}
```
### Maven
```
<project>
  ...
  <dependencies>
    ...
    <dependency>
      <groupId>org.stagemonitor</groupId>
      <artifactId>stagemonitor-web</artifactId>
      <version>[VERSION]</version>
    </dependency>
    ...
  <dependencies>
  ...
</project>
```

### No dependency management
If you are not using maven or gradle, you have to build stagemonitor manually to get all transitive dependencies.
  - clone this repo `git clone https://github.com/stagemonitor/stagemonitor.git`
  - `cd stagemonitor`
  - check out the latest release tag `git checkout [VERSION]`
  - execute `./gradlew copyToLib` (Linux) `gradlew.bat copyToLib` (Windows)
  - include the following jars into your project (for example `WEB-INF/lib`)
    - `stagemonitor-web-[version].jar`, which is in `stagemonitor-web/build/libs/lib`
    - all transitive dependencies for stagemonitor-web, which are in `stagemonitor-web/build/libs/lib`

## slf4j binding
Also make sure, that you have the appropriate [slf4j binding](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.slf4j%22) in your classpath. For example, if you are using `log4j 1.2` for your logging, check if you have [`slf4j-log4j12`](http://search.maven.org/#artifactdetails%7Corg.slf4j%7Cslf4j-log4j12%7C1.7.7%7Cjar) in your classpath. Otherwise you won't be able to see logs from stagemonitor. 

## servlet-api
Stagemonitor requires at least servlet-api 3.0 and your `web.xml` must not contain `metadata-complete="true"`. If your usecase requires `metadata-complete="true"`, please create an issue.

# `web.xml`
Make sure, that you have set the `display-name`. Alternatively, you can use the [`stagemonitor.applicationName`](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#application-name) property of the `stagemonitor.properties` configuration file.
```
<display-name>name of your application</display-name>
```

# Create stagemonitor configuration file

To configure stagemonitor, create a `stagemonitor.properties` file at `src/main/resources`. If you are not using a maven-style project layout just make sure that the file is located at the root of the classpath. In the end it has to be under `WEB-INF/classes`, if you have a web application.

All configuration options are listed [here](https://github.com/stagemonitor/stagemonitor/wiki/Configuration).
To tell the profiler which packages to instrument, add the following line:
```
stagemonitor.instrument.include=org.example.app
```

Replace `org.example.app` with the package name of your application.

If you want different configuration for different environments, check out the [Environment specific configuration](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#environment-specific-configuration) guide of the configuration section.

Please do read the [configuration options](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options) tagged with `security-relevant` before using stagemonitor in production!

# Spring Boot
If you are using spring boot and are not creating a war that is deployed on a servlet container, you need to add a little workaround:

 * First, implement the `EmbeddedServletContainerCustomizer` interface
 * Override the `customize` method as shown below

```
@SpringBootApplication
public class Application implements EmbeddedServletContainerCustomizer {

    public static void main(String[] args) throws Exception {
        SpringApplication.run(SampleWebUiApplication.class, args);
    }

    @Override
    public void customize(ConfigurableEmbeddedServletContainer container) {
        container.addInitializers(new ServletContextInitializer() {
            @Override
            public void onStartup(ServletContext servletContext) throws ServletException {
                new WebPlugin().onStartup(null, servletContext);
                // uncomment if you are using the alerting plugin
                // new AlertingPlugin().onStartup(null, servletContext);
            }
        });
    }
}
```

***

Continue with [[Step 2: In Browser Widget]]
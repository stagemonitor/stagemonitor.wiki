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

### Stagemonitor for Spring
If you are using Spring-MVC, use the dependency `compile 'org.stagemonitor:stagemonitor-spring-mvc:<version>'`. The advantage is, that all URLs that end at the same Spring MVC controller method are grouped together and are given a descriptive name that derives from the method name. Example:

![gouped requests](https://cloud.githubusercontent.com/assets/2163464/2986962/5686534c-dc49-11e3-95c8-47198bb6411c.png)

Otherwise, the request name will be the same as the URL. However, you can use regular expressions to map a descriptive name to group of URLs without Spring MVC. See [Configuration(https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options#group-urls-regex) for more information.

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
This step is optional for getting started, but as soon as you want to customize stagemonitor's behavior, you will need this.

Please do read the [configuration options](https://github.com/stagemonitor/stagemonitor/wiki/Configuration-Options) tagged with `security-relevant`!

To configure stagemonitor, create a `stagemonitor.properties` file. It must be located at the root of the classpath. For example, if you are using maven project layout conventions, place the file under `src/main/resources`. In the end it has to be under `WEB-INF/classes`, if you have a web application. All configuration options are listed [here](https://github.com/stagemonitor/stagemonitor/wiki/Configuration).
For now, you don't have to add anything.

If you want different configuration for different environments, check out the [Environment specific configuration](https://github.com/stagemonitor/stagemonitor/wiki/Configuration#environment-specific-configuration) guide of the configuration section.

***

Continue with [[Step 2: Log Only Monitoring/In Browser Widget]]
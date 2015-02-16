# Live Demo
If you just want to play with the in browser widget you can visit http://stagemonitor-demo.isys-software.de. Currently, there is no live demo for the Kibana and Grafana dashboards.

# Quick Start with Demo Application
## Set up environment with docker
 * [Install docker](https://docs.docker.com/)
 * Follow the getting started instructions of the [stagemonitor docker image](https://github.com/stagemonitor/stagemonitor-docker#getting-started-with-dockerhub)

## Set up Spring PetClinic 
 * Download [Apache Tomcat 7](http://tomcat.apache.org/download-70.cgi)
 * Get petclinic `git clone https://github.com/stagemonitor/spring-petclinic`
 * Build war by executing `cd spring-petclinic; mvn package`
 * Copy `target/petclinic.war` to `tomcat-dir/webapps/`
 * Optional (to activate the call tree profiler)
   * [Download AspectJ weaver](http://search.maven.org/remotecontent?filepath=org/aspectj/aspectjweaver/1.8.2/aspectjweaver-1.8.2.jar)
   * Add [`-javaagent:/path/to/aspectjweaver-<version>.jar`](https://github.com/stagemonitor/stagemonitor/wiki/Step-2%3A-Log-Only-Monitoring-In-Browser-Widget#set--javaagent-jvm-option) JVM Option flag to `tomcat-dir/bin/setenv.sh`
 * Start Tomcat `tomcat-dir/bin/startup.sh` (Unix) `tomcat-dir\bin\startup.bat` (Windows)
 * Take a look around in PetClinic at `http://localhost:8080/petclinic`

## Explore the Dashboards
 * Go to `http://localhost:8888/kibana/`* for the Requests and Call Stacks dashboard ([screenshot](https://github.com/stagemonitor/stagemonitor#analyze-requests-and-call-stacks))
 * Go to `http://localhost:8888/grafana/`* for the metric dashboards ([screenshot](https://github.com/stagemonitor/stagemonitor#http-request-metrics))
  * Due to a bug in grafana, you have to activate the filters manually as explained [here](https://github.com/stagemonitor/stagemonitor/wiki/Dashboards#filtering) for the dashboards to work.

`*` if you are using boot2docker, you have to replace localhost with `192.168.59.103` (or the ip returned by the command `boot2docker ip`)

# Set up stagemonitor with your own Application
You can also view the commits of the example integration of stagemonitor into the demo application Spring PetClinic: https://github.com/stagemonitor/spring-petclinic/commits/master

 * [Step 1: Prerequisites](https://github.com/stagemonitor/stagemonitor/wiki/Step-1:-Prerequisites)
 * [Step 2: Log Only Monitoring/In Browser Widget](https://github.com/stagemonitor/stagemonitor/wiki/Step-2%3A-Log-Only-Monitoring-In-Browser-Widget)
 * [Step 3: Requests and Call Stacks Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Requests-and-Call-Stacks-Dashboard)
 * [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
 * [Next Steps](Next-Steps)


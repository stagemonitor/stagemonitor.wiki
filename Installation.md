# Quick Start with Demo Application
## Set up environment with docker
 * [Install docker](https://www.docker.io/gettingstarted/#h_installation)
 * Follow the getting started instructions of the [stagemonitor docker image](https://github.com/stagemonitor/stagemonitor-docker#getting-started)

## Set up Spring PetClinic
 * `git clone https://github.com/stagemonitor/spring-petclinic`
 * [Download AspectJ weaver](http://search.maven.org/remotecontent?filepath=org/aspectj/aspectjweaver/1.7.3/aspectjweaver-1.7.3.jar)
 * Start Spring PetClinic, for example in Tomcat, with the `-javaagent:/path/to/aspectj.jar` JVM option. Don't use port 8080 or 8181, as they are used by docker
 * Have a look around in PetClinic

## Explore the Dashboards
 * Go to `http://localhost:8080/kibana/` for the Requests and Call Stacks dashboard ([screenshot](https://github.com/stagemonitor/stagemonitor#analyze-requests-and-call-stacks))
 * Go to `http://localhost:8080/grafana/` for the metric dashboards ([screenshot](https://github.com/stagemonitor/stagemonitor#http-request-metrics))

# Set up stagemonitor with your own Application
 * [Step 1: Prerequisites](https://github.com/stagemonitor/stagemonitor/wiki/Step-1:-Prerequisites)
 * [Step 2: Log-Only-Monitoring](https://github.com/stagemonitor/stagemonitor/wiki/Step-2:-Log-Only-Monitoring)
 * [Step 3: Requests and Call Stacks Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Requests-and-Call-Stacks-Dashboard)
 * [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
 * [Next Steps](Next-Steps)


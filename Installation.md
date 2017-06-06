# Requirements
|   | Minimum Version  | Notes |
|---|---|---|
|Java | 6 | A JDK is strongly recommended. If you want to use stagemonitor with a JRE (< 9), you have to add the following command line argument to the start of the JVM: `-javaagent:/path/to/byte-buddy-agent-<version>.jar`|
| Servlet API | 3 | |
| Elasticsearch | 5 | |
| Grafana | 5 | |
| Kibana | 4 | |



# Option 1: Live Demo
If you just want to play with the in browser widget you can visit http://stagemonitor-demo.isys-software.de. Currently, there is no live demo for the Kibana and Grafana dashboards.

# Option 2: Quick Start with Demo Application
## Set up environment with docker
* Install [Docker](https://docs.docker.com/engine/installation/) and [docker-compose](https://docs.docker.com/compose/install/)

## Set up Spring PetClinic
Just execute these simple commands in a terminal (if you are using docker toolbox, use the 'Docker Quickstart Terminal')
```
git clone https://github.com/stagemonitor/spring-petclinic.git
cd spring-petclinic
# spins up the stagemonitor backend and dashboards, requires docker and docker-compose
docker-compose up -d
# get server IP address, change interface from eth0 as needed
SERVER_IP=`ifconfig eth0 | grep "inet addr" | awk -F: '{print $2}' | awk '{print $1}'`
sed -i "s/192.168.99.100/$SERVER_IP/" src/main/resources/stagemonitor.properties
mvn tomcat7:run
```

## Explore the Dashboards
 * Go to [http://localhost:9966/petclinic](http://localhost:9966/petclinic) to visit some pages in PetClinic and to inspect the application with stagemonitor's in browser widget.
 * Explore the [Kibana Dashboards](https://github.com/stagemonitor/stagemonitor/wiki/Step-2:-Request-Analysis-Dashboard#using-the-kibana-dashboard)
 * Explore the [Grafana Dashboards](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Metrics-Dashboard#open-grafana)

# Option 3: Set up stagemonitor with your own Application
You can also view the commits of the example integration of stagemonitor into the demo application Spring PetClinic: https://github.com/stagemonitor/spring-petclinic/commits/master

 * [[Step 1: In Browser Widget]]
 * [[Step 2: Request Analysis Dashboard]]
 * [[Step 3: Metrics Dashboard]]
 * [[Next Steps]]

If you want to include stagemonitor into a non servlet based application, look [here](https://github.com/stagemonitor/stagemonitor/wiki/Integrate-stagemonitor-into-non-servlet-based-applications)

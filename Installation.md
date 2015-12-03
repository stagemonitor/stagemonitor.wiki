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
docker-compose up -d # spins up the stagemonitor backend and dashboards, requires docker and docker-compose
mvn tomcat7:run
```

## Explore the Dashboards
 * Go to [http://localhost:9966/petclinic](http://localhost:9966/petclinic) to visit some pages in PetClinic and to inspect the application with stagemonitor's in browser widget.
 * Go to [http://localhost:5601](http://localhost:5601)/http://192.168.99.100:5601 * (if using docker toolbox) for the Requests and Call Stacks dashboard ([screenshot](https://github.com/stagemonitor/stagemonitor#analyze-requests-and-call-stacks))
 * Go to [http://localhost:3000](http://localhost:3000)/http://192.168.99.100:3000 * (if using docker toolbox) for the metric dashboards. The default credentials are admin/admin ([screenshot](https://github.com/stagemonitor/stagemonitor#http-request-metrics))
  * You have to [create an API token](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Metrics-Dashboard#create-api-token) in order for stagemonitor to configure the dashboards for you.

`*` Your docker IP may be different. Execute the command `docker-machine ip default` to get the actual IP.

# Option 3: Set up stagemonitor with your own Application
You can also view the commits of the example integration of stagemonitor into the demo application Spring PetClinic: https://github.com/stagemonitor/spring-petclinic/commits/master

 * [Step 1: Prerequisites](https://github.com/stagemonitor/stagemonitor/wiki/Step-1:-Prerequisites)
 * [Step 2: Log Only Monitoring/In Browser Widget](https://github.com/stagemonitor/stagemonitor/wiki/Step-2%3A-In-Browser-Widget)
 * [Step 3: Requests and Call Stacks Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-3:-Requests-and-Call-Stacks-Dashboard)
 * [Step 4: Metrics Dashboard](https://github.com/stagemonitor/stagemonitor/wiki/Step-4:-Metrics-Dashboard)
 * [Next Steps](Next-Steps)


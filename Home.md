![stagemonitor-h100px](https://cloud.githubusercontent.com/assets/2163464/3024655/c9270800-dffb-11e3-8647-e5f71ecccc70.png)


To get started with stagemonitor, check out the [installation](https://github.com/stagemonitor/stagemonitor/wiki/Installation) page.

## Architecture
```
 +-----------------+          +-------------+           +---------------------------+
 |Your application |          |Elasticsearch|           | Kibana/Grafana            |
 |                 |          |             |           |                           |
 |                 |          |             |           | The Kibana and Grafana    |
 | +-------------+ |          |             |           | dashboards visualize      |
 | |stagemonitor +------------>             <-----------+ metrics and let you       |
 | +-----+-------+ |    |     |             |           | analyze captured requests |
 +-------|---------+    |     +-------------+           +---------------------------+
         |              |
         |      Stagemonitor sends metrics and details
         |      about requests (request traces)
         |      to Elasticsearch
         |
 +-------v-----------+
 | In browser widget |
 |                   |
 | Lets you analyze  |
 | metrics and call  |
 | trees in your     |
 | browser without   |
 | installing a      |
 | backend           |
 +-------------------+

```
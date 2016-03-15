![stagemonitor-h100px](https://cloud.githubusercontent.com/assets/2163464/3024655/c9270800-dffb-11e3-8647-e5f71ecccc70.png)


To get started with stagemonitor, check out the [installation](https://github.com/stagemonitor/stagemonitor/wiki/Installation) page.

## Architecture
```
,-----------------.      ,-------------.     ,---------------------------.
| Your Java       |      |Elasticsearch|     | Kibana/Grafana            |
| application     |      |(or Graphite/|     | The Kibana and Grafana    |
| ,-------------. |      | InfluxDB)   |     | dashboards visualize      |
| |stagemonitor |-------->             <-----| metrics and let you       |
| '-----+-------' |  |   |             |     | analyze captured requests |
`-------|---------'  |   `-------------'     `---------------------------'
        |            |
        |      The sagemonitor agent sits inside your 
        |      application and sends metrics and details
        |      about requests (request traces)
        |      to Elasticsearch. Metrics can optionally
        |      be sent to Graphite or InfluxDB.
,-------v-----------.
| In browser widget |
|                   |
| Lets you analyze  |
| metrics and call  |
| trees in your     |
| browser without   |
| installing a      |
| backend           |
`-------------------'
```
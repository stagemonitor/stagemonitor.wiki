stagemonitor is using Grafana and Kibana to present the collected data to you. To get familiar with those dashboards, refer to their documentation.

# Grafana
 * Feature guide: [[http://grafana.org/docs/features/intro/]]
 * Short intro video: [[https://www.youtube.com/watch?v=OUvJamHeMpw]]
 * Video workshop: [[http://vimeo.com/95316672]]
 * Live Demo: [[http://play.grafana.org/#/dashboard/file/default.json]]

## Filtering
![filtering](https://cloud.githubusercontent.com/assets/2163464/3204665/3f06eb4a-edac-11e3-9eb4-a03060ce764b.png)

In every Grafana dashboard, you can select a particular application, instance and host in this section. If you select All, you will get aggregated statistics.

### Known issue of filtering
If you open a Grafana dashboard for the first time, you will probably see a error stating, that 'application is not defined'. To resolve that issue, click on the edit button next to the application filter and click update. Then select your application again, choose 'All' in the instance filter and finally choose 'All' in the host filter as well. After that save the dashboard. Every time you send metrics from a new application, instance or host, you have to repeat this procedure.

If you (like us) don't like this behavior, vote for the following Grafana issue by leaving a '+1' comment: https://github.com/grafana/grafana/issues/341

# Kibana
 * Overview: [[http://www.elasticsearch.org/overview/kibana/]]
 * Reference documentation: [[http://www.elasticsearch.org/guide/en/kibana/current/index.html]]
 * Video workshop: [[http://vimeo.com/95297576]]
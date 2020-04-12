# Session 06

## Add Monitoring to Your Systems

We implemented monitoring using Prometheus for metrics scraping and Grafana for metrics visualization.
In order to easily collect metrics in our Ruby application, we use the prometheus-client gem. We use it in our application as follows:
```ruby
prometheus = Prometheus::Client.registry
http_requests_counter = prometheus.counter(:minitwit_app_http_requests, docstring: 'A counter of HTTP requests made to enpoints of the app', labels: %i[method endpoint])
cpu_load_gauge = prometheus.gauge(:minitwit_app_cpu_load, docstring: 'A gauge of CPU load')
http_response_duration_histogram = prometheus.histogram(:minitwit_app_http_response_duration, docstring: 'A histogram tracking http response time', labels: %i[method endpoint])
```
This snippet create a counter, a gauge and a histogram, respectively. They are different ways of structuring metrics.
Afterwards we can collect e.g, the number of requests to a specific endpoint in the application and the response time, as follows:
```ruby
http_requests_counter.increment(labels: { endpoint: r.path, method: r.request_method })
http_response_duration_histogram.observe(Time.now - response_start_time, labels: { endpoint: r.path, method: r.request_method })
```
In order to make these metrics accesible to the prometheus container running on our server, we use the exporter middleware that is a part of the prometheus-client gem. The is setup in the config.ru file of the respective application:
```ruby
require 'prometheus/middleware/exporter'
use Prometheus::Middleware::Exporter
```
This middleware creates a /metrics endpoint in the application which gives access to all the gathered metrics.
The prometheus container collects metrics from a number of monitored applications, which is specified in the prometheus.yml file:

```yml
global:
  scrape_interval: 60s
  evaluation_interval: 60s

  external_labels:
    monitor: "codelab-monitor"

rule_files:
  - "prometheus.rules.yml"

scrape_configs:
  - job_name: "itu-minitwit-app"

    static_configs:
      - targets: ["devops_minitwit_app:80"]
        labels:
          group: "production"

  - job_name: "itu-minitwit-api"

    static_configs:
      - targets: ["devops_minitwit_api:1337"]
        labels:
          group: "production"
```
Here, at an interval of 60 seconds, the prometheus container will scrape the specified targets' metrics endpoint. The targets in our case, are the app and the api.

Lastly, in order to visualize the metrics gathered by prometheus, we are also running a Grafana container, which is accesible on port 3000. Here, after setting the prometheus container as the data source, we use the visualization capabilities of Grafana in order to display different information about the state of the monitored systems.


## Software Maintenance

We took this forced software maintenance as a chance to re-think the way our system is built. Before it, the API and APP were contained into a single container. This kind of architecture is trouble maker because we would always need to shutdown both the APP and the API in order to issue a new version for one of them. We thus have decided to build two container for the APP and the API respectively. This way it is easier to deploy them and fix issues on the go. 

## Presentation

The presentation was used to show the GitHub repository with its project management and introduction to the code base and deployment pipelines.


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

To start off we added some basic logging by attaching a middleware to our application boot file. This will write every access that is happening to a log file. This can then used to identify high frequency of requests or other interesting metrics.

TODO: add more information

## Software Maintenance

We took this forced software maintenance as a chance to re-think the way our system is built. Before it, the API and APP were contained into a single container. This kind of architecture is trouble maker because we would always need to shutdown both the APP and the API in order to issue a new version for one of them. We thus have decided to build two container for the APP and the API respectively. This way it is easier to deploy them and fix issues on the go. 

## Presentation

The presentation was used to show the GitHub repository with its project management and introduction to the code base and deployment pipelines.


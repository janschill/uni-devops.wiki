# Session 08

## Add Logging and Elk stack
In order to do simple logging we're using the standard ruby 'logger' gem.
It allows simple logging to a file.
It can be used as follows:
```ruby
logger = Logger.new('/var/www/log/api.log', 10, 1_024_000)
logger.info('Initializing API')
```
App/Api logging happens in the files app.log and api.log, respectively.
Furthermore, we are also using the Rack middleware logger, in order to log all requests to the API/APP. Logging of these requests happen in the file access.log.
For this to work on the app and api containers, the following volume lines were added to the docker-compose file in the root:
```yml
app:
    ...
    volumes:
      - /root/db:/var/www/db
      - /root/log:/var/www/log
    ...
  api:
    ...
    volumes:
      - /root/db:/var/www/db
      - /root/log:/var/www/log
    ...
```
In order to easily browse these logs we also introduced the ELK stack, which consists of Elastisearch for searching and querying the logs, logstash for ingesting the logs from the log files and Kibana for visualizing the logs. These 3 instances are run in docker containers as described in the docker-compose file in the logging_elk directory.
The configuration of logstash is as follows:
``` conf
input {
	file {
        path => "/usr/share/logstash/log/*"
		start_position => "beginning"
    }
}

output {
	elasticsearch {
		hosts => "elasticsearch:9200"
		user => "elastic"
		password => "    "
	}
}

```
The configuration tells logstash to look for log files in the /usr/share/logstash/log/ folder and output them to the elastisearch instance running on port 9200.

## SLA

## Software Maintenance

In order to use subdomains with our current server environment we introduced a reverse proxy using NGINX. This is done by extending the configuration of NGINX using the Docker image `jwilder/nginx-proxy`.
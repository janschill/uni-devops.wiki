# Session 08

## 1) Add Logging and Elk stack
In order to do simple logging we're using the standard ruby 'logger' gem.
It allows simple logging to a file.
It can be used as follows:
```ruby
logger = Logger.new('/var/www/log/api.log', 10, 1_024_000)
logger.info('Initializing API')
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

## Add your filters / logstash plugins configuration here

output {
	elasticsearch {
		hosts => "elasticsearch:9200"
		user => "elastic"
		password => "secret"
	}
}

```

## 2) SLA

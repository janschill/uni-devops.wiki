# Session 08

## 1) Add Logging and Elk stack
In order to do simple logging we're using the standard ruby 'logger' gem.
It allows simple logging to a file.
It can be used as follows:
```ruby
logger = Logger.new('/var/www/log/api.log', 10, 1_024_000)
logger.info('Initializing API')
```

## 2) SLA

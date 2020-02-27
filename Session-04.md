# Session 04

## 1) Complete implementing an API for the simulator in your ITU-MiniTwit.

## 2) Creating a CI/CD setup for your ITU-MiniTwit.

### Serving a Rack-based Ruby web app

When using the built-in Rack server interface a `config.ru` file will be used as _point of entry_ (POI). With the command `rackup` or `bundle exec rackup` the a web server can be started. When serving the web app on a remote server some configuration should be done.
To run the app on a specific port the `p`-flag can be used. Also the environment should be set and it should be daemonized (so it is running in the background), the _process identifier_ (PID) can be store in a file with `-P`:

```bash
$ rackup -D -E PRODUCTION -p 80 -P server.pid
```

### Dockerizing our api and web app
To stop the problem "it works on my machine" we have dockerized both the Ruby API and the Ruby web app. To dockerize both projects we created a `Dockerfile` which specifies how the docker image should be created. From this image we can create a container
```
docker build -t 'minitwit:1.0' . && docker run -p 80:80 -p 1337:1337 --rm -it minitwit:1.0
```
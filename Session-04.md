# Session 04

## 1) Complete implementing an API for the simulator in your ITU-MiniTwit.

## 2) Creating a CI/CD setup for your ITU-MiniTwit.

### Serving a Rack-based Ruby web app

When using the built-in Rack server interface a `config.ru` file will be used as _point of entry_ (POI). With the command `rackup` or `bundle exec rackup` the a web server can be started. When serving the web app on a remote server some configuration should be done.
To run the app on a specific port the `p`-flag can be used. Also the environment should be set and it should be daemonized (so it is running in the background), the _process identifier_ (PID) can be store in a file with `-P`:

```bash
$ rackup -D -E PRODUCTION -p 80 -P server.pid
```

### Using Rake to run tasks

[Rake](https://github.com/ruby/rake) is the default task-runner for Ruby projects. It is useful for reoccurring and straight-forward tasks that can be easily automated, like: creating and seeding a database, starting the application and exposing it on a web server.
When the Rake gem is installed, it will look for a `Rakefile` in the root of the project. In there different tasks can be described, which will then be executed:

```bash
bundle exec rake db:create
```

Because the `control.rb` is doing exactly this, it is not needed once Rake is fully implemented with all the functionality the `control.rb` was doing.

### Dockerizing our API and web app

To stop the problem "it works on my machine" we have dockerized both the Ruby API and the Ruby web app. To dockerize both projects we created a `Dockerfile` which specifies how the Docker image should be created. From this image we can create a container

```bash
docker build -t 'minitwit:1.0' . && docker run -p 80:80 -p 1337:1337 --rm -it minitwit:1.0
```

### Introducing Travis CI

In order to automate the continuous update of our web application, and in order to perform some test, we have decided to integrate a Continuous Integration tool. In our case, we use Travis, because it had the best learning curve for us all.

### Workflow through travis

We have two main branch; Master and Production. The production branch is updated once a week, the night of the release, whereas the Master branch is updated time to time with our new addition. Knowing that, we have setup two stage integration with Travis, called :
- Test
- Deploy
The test build will be trigger every time one of us is trying to open up a pull request on the master and production branch. This way we can unit test the branch automatically and finally skipping the manual testing. For the moment, the test build only build the docker image, and succeed if the image has been created with success. We then have a deploy build, which is triggered only when one of us merge master to production via a PR. This way, a container is build from the PR, and pushed to dockerhub, and then retrieved from our server to be put up online.
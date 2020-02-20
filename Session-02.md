# Session 02

## Refactor ITU-MiniTwit to another language of your choice.

### Ruby tools

When working with Ruby a convenient way of versioning the releases of Ruby is using the tool `rbenv`. `rbenv` hooks into Ruby commands and determines which Ruby version to use specified by the current working directory. One way which we will be using to set the Ruby version is by having a file called `.ruby-version` with the version number as its content, in the root directory. `rbenv` will parse this file and make sure that this version is installed. In combination with `bundler`, which is a tool to install exactly the gem versions set by the project, a flawless versioning of Ruby and all the project's gems is given.

#### Install `rbenv` and `bundler`
```bash
# Installing rbenv
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
cd ~/.rbenv && src/configure && make -C src
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
~/.rbenv/bin/rbenv init
# Make sure this is in your ~/.bashrc: `eval "$(rbenv init -)"
# If done restart shell to make sure changes are properly loaded
`
# Installing ruby-build for list of Ruby versions
cd ~/.rbenv/plugins/ruby-build
git pull

# rbenv doctor
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash

# Installing bundler
gem install bundler # make sure it is installed locally using rbenv
```
When issues during installation arise or one of the tools is not behaving as expected, refer to the installation guides provided on their GitHub repositories or homepages:
https://github.com/rbenv/rbenv#basic-github-checkout and https://bundler.io/

#### How to use

Run `rbenv install` to install the version specified in the file `.ruby-version` run `bundle` to install the gems from the Gemfile. All done.

### Refactoring `minitwit.py`

### Refactoring `flag_tool.c`

We decided that since we're rewriting the application in ruby, making the control tools into ruby scripts made sense, as this makes for easy sharing of model objects etc.
The flag_tool makes use of the Sequel gem in order to interact with the database.

### Refactoring `control.sh`

The refactoring on control.sh was rather simple. It was all about transforming bash code into ruby code (please have a look at 'Compiling Ruby' section). 

### Making tests work

### Language and framework choice

We chose to do the refactor with Ruby.

#### Options

* http://roda.jeremyevans.net/
* http://sinatrarb.com/intro.html
* https://hanamirb.org/

* https://dry-rb.org/
* https://rom-rb.org/
* http://sequel.jeremyevans.net/

#### Roda vs. Sinatra

Roda and Sinatra are web frameworks written in Ruby that bring a lot of common functionality that is needed to built a small-scale web service. Even though both frameworks are lightweight they are not only just meant for small web service. Both frameworks come with an abstraction layer for HTTP routing, which makes it easy and convenient to set up a web services fairly quickly.
The main differences between the routing is, that Roda uses a so called routing tree and Sinatra a list of routes.
A routing tree allows the nesting of different routes, for example the routing could be nested on the HTTP GET method, and then in there all different routes that should be handle by GET can be set up. Whereas in a list of routes in the worst-case the running time would be O(N) in a routing tree it is O(log n). This means the routing in Roda is faster and allows less code in the sense of DRY. Because variables or methods, whatever is needed, with a list it has to be done in every item. See this comparison for a comprehensive code snippet: [http://roda.jeremyevans.net/compare_to_sinatra.html](http://roda.jeremyevans.net/compare_to_sinatra.html).
This was the main reason why we chose Roda over Sinatra.

### Compiling Ruby

Unfortunately Ruby code cannot be compiled to byte code. This means for the refactor that the `flat_tool` will just be script written in Ruby and made executable on the shell by specifying the shebang on top of the file. Same goes for the `control.sh`.

## Start implementing an API for the simulator in your ITU-MiniTwit.

## Describe Distributed Workflow

For the distribution of tasks, we are trying to follow a "company system". We are splitting the work into features, that can be seen in the issues tab on GitHub and also in our Kanban board in the Projects tab. This allows easy assignment of tasks and gives a good overview and the process of tasks. From there, we work on the pulled task until it is a finished product, and can be considered as suitable for merging into master. Once it reaches this state, we create a pull request to master. Because not everybody gets to work on everything, we have setup a rule on pull requests, such as we should always assign all of us to review it. This way, everybody gets to see everything, even tough they hadn't had the chance to work on it. The pushing directly to master is disabled.

1. Create a new branch
2. Make your changes
3. Create Pull Request
4. Get a review from everyone (so all of us have the chance to have a look at everything)
5. Merge into master
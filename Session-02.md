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

### Refactoring `control.sh`

### Making tests work

### Language and framework choice

We chose to do the refactor with Ruby.

#### Options

* http://roda.jeremyevans.net/
* http://sinatrarb.com/intro.html
* https://hanamirb.org/

* https://dry-rb.org/
* https://rom-rb.org/

#### Sinatra

Sinatra was recommended by the lecturer. For this reason we are using it, but will report back why this might have been a good fit or not. (Also, Sinatra is (as per the documentation) good for small web applications, which is the case for us).

### Compiling Ruby

Unfortunately Ruby code cannot be compiled to byte code. This means for the refactor that the `flat_tool` will just be script written in Ruby and made executable on the shell by specifying the shebang on top of the file. Same goes for the `control.sh`.

## Start implementing an API for the simulator in your ITU-MiniTwit.

## Describe Distributed Workflow
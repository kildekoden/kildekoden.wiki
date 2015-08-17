# Install

### Requirements

GHREPO.info requires a web server able to serve `php 5.4+` applications. `Composer` and `Bower` are used for package management.

As an alternative, a [shell script](bootstrap.sh) has been included to setup and configure this app in a virtual. Just run `vagrant up` and then navigate to [http://192.168.33.10](http://192.168.33.10).

### Configure

_If only demoing this project, you may skip this section._

The [default configuration file](source/app/config/.env.default) should be copied to `.env`. This new file is where you will set your [local] application name, Google Analytics ID, debug level, database connection details, etc.
# HOWTO: install & configure Monit on Ubuntu
Install & configure Monit for checking MongoDB/web server status.

- see: [D.O. tutorial on Monit](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-monit)
- see: [Monit documentation](https://mmonit.com/monit/documentation/monit.html)
- the Monit embedded http server is useful only if you want to issue monit commands from
  the command line (it uses HTTP to talk to the demon);
  seems that on some versions of Ubuntu it needs to be active to allow connections from
  localhost (for instance, when lanunching: > monit status)


### Install:
Install vim to edit config files (otherwise, use "nano" editor):

    > sudo apt-get install vim

Install sendmail to send out mail notifies on process events:

    > sudo apt-get install sendmail

Install monit:

    > sudo apt-get install monit

Add monit to the startup scripts:

    > sudo update-rc.d monit defaults


#### Edit config file:
Update the configuration file, and setup the processes that needs to be monitored (web server, DB server, whatever...)

    > sudo vim /etc/monit/monitrc

See below for some configuration examples.


***

### Commands:
Some misc command examples.

#### Launch manually:
    > monit

#### Check status:
    > monit status

#### Relaunch service:
    > monit reload

#### Quit service:
    > monit quit



#### Setup for resource monitoring
Config. setup for resource monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]_----8<----_

    # [...]
    check system localhost
      group system
      if memory usage > 85% then alert
      if cpu usage (user) > 95% then alert
      if cpu usage (system) > 50% then alert
    # [...]

_----8<----_


#### Setup for Apache2 monitoring
Config. setup for Apache2 monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]_----8<----_

    # [...]
    check process apache2 with pidfile /run/apache2/apache2.pid
      group server
      start program = "/etc/init.d/apache2 restart" with timeout 30 seconds
      stop program  = "/etc/init.d/apache2 stop"
    # [...]

_----8<----_


#### Setup for NGinx monitoring
Config. setup for NGinx monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]_----8<----_

    # [...]
    check process nginx with pidfile /var/run/nginx.pid
        start program = "/etc/init.d/nginx start"
        stop program = "/etc/init.d/nginx stop"
    # [...]

_----8<----_



#### Test config. file syntax
Useful after each modify to the config file:

    > monit -t


#### Start all monitored programs:
    > monit start all


***


#### Monit config file examples:

_----8<----_[`> vi /etc/monit/monitrc`]_----8<----_

    set daemon 120            # check services at 2-minute intervals
      with start delay 120    # optional: delay the first check by 2-minutes (by

    set logfile /var/log/monit.log
    set idfile /var/lib/monit/id
    set statefile /var/lib/monit/state
    set mailserver localhost

    set eventqueue
        basedir /var/lib/monit/events # set the base directory where events will be stored
        slots 100                     # optionally limit the queue size

    set mail-format { from: do-not-reply@master-goggles.org }

    set alert webmaster@master-goggles.org not on { instance, action }

    set httpd port 2812 and
      use address localhost  # only accept connection from localhost
      allow localhost        # allow localhost to connect to the server and
    # allow admin:monit      # require user 'admin' with password 'monit'
      allow @monit           # allow users of group 'monit' to connect (rw)
      allow @root
      allow @users readonly  # allow users of group 'users' to connect readonly

    check system localhost
      group system
      if memory usage > 85% then alert
      if cpu usage (user) > 95% then alert
      if cpu usage (system) > 50% then alert

    #
    # Possible MongoDB config [Steve A., 20160114]
    #
    # => _**YET TO BE TESTED ON A STAGING SERVER**_ <=
    #
    check process mongod matching "/usr/bin/mongod"
      group database
      start program = "service mongod start"
      stop  program = "service mongod stop"
      if failed host 127.0.0.1 port 27017 protocol http
        and request "/" with timeout 10 seconds then restart
      if 5 restarts within 5 cycles then timeout

    # ...Or, in case a PID/Lock file is available:
    #
    #  check process mongodb with pidfile /var/lib/mongodb/mongod.lock
    #     group database
    #     start program = "/etc/init.d/mongodb start"
    #     stop  program = "/etc/init.d/mongodb stop"
    #     if failed host 127.0.0.1 port 28017 protocol http
    #       and request "/" with timeout 10 seconds then restart
    #     if 5 restarts within 5 cycles then timeout

    ###############################################################################
    ## Includes
    ###############################################################################
    ##
    ## It is possible to include additional configuration parts from other files or
    ## directories.
    #
    include /etc/monit/conf.d/*

_----8<----_

# HOWTO: SysOps: Full web-app server setup, step-by-step

## Synopsis:

This is a full, step-by-step, scripted guide to build up a full web-app & DB server from scratch.
This guide assumes that the machine running the DB server instance and the web-app server instance are the same remote machine.


## References:

- [Ubuntu 14 LAMP server](https://www.digitalocean.com/community/tutorials/how-to-launch-your-site-on-a-new-ubuntu-14-04-server-with-lamp-sftp-and-dns)
- [Ubuntu 14 initial server setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)
- [Capistrano docs](http://capistranorb.com/)



## Script:

Assuming the server image has been already created with an Ubuntu 14+ install, what follows is a tested & working scripted config/setup guide, with step-by-step commands.

The script works for any available deploy configuration. Obviously, substitute any actual deploy domain with the one used for the server deploy.
For instance, most of the commands refer to the "ocean.rb" deploy configuration, which points to `master-goggles.org`.



### Step 1: "essentials".

Follow ["essentials"](HOWTO-sysops-server_setup_step_01).



### Step 2: SSH password-less access:

Follow [SSH password-less access](HOWTO-sysops-server_setup_step_02) and [GitHub SSH key-based access](HOWTO-sysops-server_setup_step_02_1).



### Step 3: Mailer config.

Follow [Mailer config](HOWTO-sysops-server_setup_step_03).



### [Step 4](HOWTO-sysops-step_by_step_full_server_setup#apache2): Web server (Apache2) config.

Assuming to use Apache2 (instead of NGIX)...


#### Install & configure Apache2:
_[Remote]_


    $ apt-get install apache2




### Step 5: MariaDB/MySQL install & config.

Follow [MariaDB/MySQL install & config](). _TODO_



### Step 6: RVM install & config.

Follow [RVM install & config](HOWTO-sysops-server_setup_step_06).



### Step 7: Passenger install & config.

Follow [Passenger install & config](HOWTO-sysops-server_setup_step_07).



### [Step 8](#cold_deploy): "Cold" deploy & "finishing touches".

#### Apache2 additional required mod list:

Enable `mod_rewrite`:

    $ sudo a2enmod rewrite


Enable `mod_expires`:

    $ sudo a2enmod expires


Enable `mod_headers`:

    $ sudo a2enmod headers


_[OPTIONAL]_

Install & enable `mod_xsendfile` for file download:

    $ sudo apt-get install libapache2-mod-xsendfile


Disable default HTML demo-page:

    $ sudo a2dissite 000-default


Restart with:

    $ sudo service apache2 reload


#### _"Cold"_ deploy: 1-st time configuration

_[OPTIONAL / Remote]_

Make sure the global, default Git user name (used for git-pull) is equal to the one contained in the Capistrano deploy config file (for instance, when launching `cap production deploy:setup`, the related config. file is "`config/deploy/production.rb`")

    $ git config --global user.name "steveoro"


_TODO_ _(It should work with the values provided by the deploy config file)_



#### Prepare repo tree

_[OPTIONAL / Remote]_

Create the sub-dir for capistrano deployment, if missing: `/var/www/master-goggles.org`. The current deploy script takes care of this too.



#### First time deploy

Make sure the `config/deploy` archive has been unpacked into the app root, since it contains both the templates and the possible configurations for the various kind of deploys.

If everything is in place,

_[Local]_

    $ ROLES=app cap ocean deploy:setup
    $ ROLES=app cap ocean deploy:check
    $ ROLES=app cap ocean git:check
    $ ROLES=app cap ocean deploy


Browse to the app site to verify that the app has been deployed.
If any error appears after the app has been restarted, check out the default Apache2 error log with:

    $ tail /var/log/apache2/error.log -n 60


Most of the times, it's either a wrong `PassengerRuby` config value or wrong access permissions on the log files.
Ensure that Passenger is properly configured as per the above procedure and ensure also that all log file are chmod 0666:

    $ chmod 0666 /var/www/master-goggles.org/shared/log/*.log
    $ service apache2 restart



#### Recurrent deploys

Whenever a re-deploy is needed, before committing the changes, if anything regarding the assets has been modified (mainly, Javascripts, images or stylesheets), since we have scripted a deploy with precompiled assets (which saves a lot of time when deploying to more than 1 server), remember always to do a:

    $ RAILS_ENV=production bundle exec rake assets:precompile


Then commit & push the changes to the repo before starting the actual deploy.
After everything has been pushed, to deploy a DigitalOcean ("ocean") server do simply a:

    $ ROLES=app cap ocean deploy


Substitute "ocean" with "staging" or "production" or anything else, according to the named context of deploy.
For a list of supported & configured possible deploys, check out the contents of the directory `config/deploy`, which is obviously distributed/given by-hand-only by the head of the staff.
Any additional deploy configuration should be created & distributed only this way due to the sensible data contained therein.



### Crontab:

Make & install a proper crontab. See dedicated HOWTO: [Crontab, recurrent job setup](HOWTO-sysops-crontab).



### Monit: install & configure (to check Mysql & Apache status):

Install & configure the Monit service. See dedicated HOWTO [Monit, process monitoring](HOWTO-sysops-monit).

- see: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-monit
- see: https://mmonit.com/monit/documentation/monit.html
- the Monit embedded http server is useful only if you want to issue monit commands from the command line (it uses HTTP to talk to the demon)

Install with `sudo apt-get install monit`.
Start the service with `service monit start`.

Edit its script/configuration file with `sudo vi /etc/monit/monitrc`.

----8<----_[$ vi /etc/monit/monitrc]_
```
    # [...]
    set daemon 180          # check services at 3-minute intervals
    with start delay 120    # optional: delay the first check by 2-minutes
    # [...]
    set logfile /var/log/monit.log
    # [...]
    set mailserver localhost
    # [...]
    set mail-format { from: monit@master-goggle.org }
    # [...]
    set alert info@master-goggle.org not on { instance, action }
    
    # [...]
    check system localhost
        group system
        if memory usage > 85% then alert
        if cpu usage (user) > 95% then alert
        if cpu usage (system) > 50% then alert

    # [...]
    
    ## Monit has an embedded web server which can be used to view status of
    ## services monitored and manage services from a web interface. See the
    ## Monit Wiki if you want to enable SSL for the web server.
    #
    set httpd port 2812 and
      use address localhost  # only accept connection from localhost
      allow localhost        # allow localhost to connect to the server and
    #  allow admin:monit      # require user 'admin' with password 'monit'
    #  allow @monit           # allow users of group 'monit' to connect (rw)
    #  allow @users readonly  # allow users of group 'users' to connect readonly
    # [...]
    
    # [Steve, 20150521] Apache 2:
    check process apache2 with pidfile /run/apache2/apache2.pid
        group server
        start program = "/etc/init.d/apache2 restart" with timeout 30 seconds
        stop program  = "/etc/init.d/apache2 stop"
    
    # [...]
    
    # Possible MySQL DB config [Steve A.] *TODO*
```
----8<----

To check file syntax:

    `$ monit -t`

To reload the configuration:

    `$ monit reload`

To start monitoring:

    `$ monit start all`

Typing `monit status` will display the monit’s details.



#### Maintenance: basic OS maint.

Update system regularly with:

_[Remote]_
```
    $ sudo apt-get update
    $ sudo apt-get upgrade
```



### Configure DNS:

- Change nameserver on DNS (it depends on the DNS provider)
- Make sure only the main domain points to the main server deployed (or the load balancer, if it's configured)
- Add an SPF record on DNS table (TEXT) for the mail server. Check out:
    - https://www.digitalocean.com/community/tutorials/how-to-use-an-spf-record-to-prevent-spoofing-improve-e-mail-reliability
    - http://www.openspf.org/FAQ/Common_mistakes
    - https://support.rackspace.com/how-to/how-to-serve-multiple-domains-using-virtual-hosts/
    - http://stackoverflow.com/questions/10144929/domain-redirect-to-another-domain-with-dns?rq=1


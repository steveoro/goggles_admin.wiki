# HOWTO: install & configure Crontab jobs

## Synopsis:

How to install a list of Rake tasks as recurrent maintenance cron jobs.

With a small Bash script it is possible to filter-out any password-bearing text so that the cron job itself can send notifications of the resulting output by plain mail.

Typically, on predefined time intervals we launch either a script or a specific rake task to perform daily backups or other recurrent jobs.


### References:

From the bash console:

    $ man crontab



#### Explanation:

To get the correct fullpath to launch rake or bundle with a command execution by crontab, use:

```
    $ which rake
    /usr/local/rvm/gems/ruby-1.9.3-p545@goggles-1.00/bin/rake
```
_(Above: an example output from an older version of Goggles running on DigitalOcean)_

```
    $ which bundle
    /usr/local/rvm/gems/ruby-1.9.3-p545@global/bin/bundle
```
_(Same machine as above)_

To edit the crontab, log to the server w/ ssh and use:

```
    $ crontab -e
```
(It opens vim)


A typical command line example (that has to be executed by crontab):

```
    $ cd /var/www/goggles.org/current && /usr/local/rvm/gems/ruby-1.9.3-p545@goggles-1.00/bin/bundle exec rake RAILS_ENV=production sql:dump
```

To load the bash environment (otherwise the bundle exec command won't work when running as root) use:

    `$ /bin/bash -l -c "<SHELL_COMMAND_TO_BE_RUN_WITH_PARAMETERS>"`

The Cronjob timing is based upon:

    minute hour day month weekday


##### Example:

    15 * * * *

=> run the *15th* minute of *every hour* of *every day*, for *every month*, *every weekday*

    00,15,30 * * * *

=> as above, but on the *0th*, *15th* and *30th* minute of *every hour*


##### Typical crontab entry for a recurrent DB backup:

A sample entry for the above rake task execution (one-liner, no password protection):

`----8<----`
```
MAILTO=steve.alloro@gmail.com

# Main Goggles maintenance:
30 2 * * * /bin/bash -l -c "cd /var/www/goggles.org/current && /usr/local/rvm/gems/ruby-1.9.3-p545@goggles-1.00/bin/bundle exec rake RAILS_ENV=production sql:dump"
```
`----8<----`



***



## HOWTO: Edit CRONTAB to execute rake tasks, with a mail message containing the output execution:

0. Log-in as root on the remote server:

`$ ssh root@<remote_server>`


1. Create a file naming it, for example, `/root/crontab_script`. The file will be the script executed by cron. Inside the script, using grep to retrieve the passwords from the current database configuration, we'll strip them out from the console output, so that we may be able to safely send the result of the execution via mail, without any sensitive information released in clear.

`$ vi /root/crontab_script`


Typically, `<PATH_TO_DEPLOY_ROOT>` is `/var/www/<SITE_NAME>/current` when deploying with Capistrano. `current` is the symlink to the current deploy version subtree.

Check out the notes section below for an explanation on how to get the exact path for `<WHICH_bundle_RESULT>`.

`----8<----` _[/root/crontab_script]_
```
    #!/bin/bash
    
    # Launch a backup task (for example), or anything else:
    cd <PATH_TO_DEPLOY_ROOT>/current
    PSSWD=$(grep -m 1 -Po "(?<=password\:\s)(.+)" <PATH_TO_DEPLOY_ROOT>/current/config/database.yml)
    <WHICH_bundle_RESULT> exec rake RAILS_ENV=production <TASK_NAMES_LIST> 2>&1 | sed "s/$PSSWD/***/g"
    
    unset PSSWD
```
`----8<---- `


#### Current working example for DigitalOcean / master-goggles.org:

The current script is named "crontab_script":

`----8<----` _[vi ~/crontab_script], version 6_
```
#!/bin/bash

# Goggles backups & cleanup:
cd /var/www/goggles.org/current
PSSWD=$(grep -m 1 -Po "(?<=password\:\s)(.+)" /var/www/goggles.org/current/config/database.yml)
/usr/local/rvm/gems/ruby-2.3.1@goggles-2.00/bin/bundle exec rake RAILS_ENV=production db:sessions:clear log:log_rotate clear:output clear:uploads sql:dump 2>&1 | sed "s/PSSWD/***/g"

# Make sure log files have 0666 priiviledges:
chmod 0666 /var/www/goggles.org/shared/log/*.log
# Un-set variable:
unset PSSWD
monit status
```
`----8<----`


2. Make it executable:

    `$ chmod +x crontab_script`


3. Edit the crontab to launch the script, adding a mail nofity and anything else may be required (such as, for instance, the Network Time Protocol update to keep the internal clock in synch with the rest of the world):

    `$ crontab -e`

`----8<----`
```
MAILTO=steve.alloro@gmail.com

# Main Goggles backup (each day @ 02:30):
# m h  dom mon dow   command
30 2 * * * /bin/bash -l /root/crontab_script

# Setup/adjust NTPDATE (each day at 00:00):
# m h  dom mon dow   command
0  0 * * * /etc/network/if-up.d/ntpdate
```
`----8<----`


4. Reload the Cron service aftewards:

    `$ service cron reload`

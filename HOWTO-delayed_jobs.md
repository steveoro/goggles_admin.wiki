## HOWTO: Use DelayedJob with status checking by Monit

Assuming Monit has already been installed and set-up following the basic installation
procedure highlighted either [here (D.O. tutorial on Monit)](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-monit)
or [here (Monit documentation)](https://mmonit.com/monit/documentation/monit.html)
the full customization needed for the app is already included in a dedicated Capistrano
task:

```
  > cap <DEPLOY_ENV_NAME> monit:deploy_config
```

This will copy (with overwrite) to the specified `DEPLOY_ENV_NAME` the required
additional service configuration for the current app. (Typically, it will add checking
for MySQL, Apache, Memory usage & DelayedJob services.)

Upon deploy, the deploy Capistrano callbacks will automatically disable both Monit and
DelayedJob on update and re-enable them at the end.


**NOTE: hand fix may be required on a 1st-time installation**
Since this new configuration file will surely add new service names to be checked for
a new installation, the subsequent full deploy for the app may fail due to a not-yet-launched
service name found in this new Monit configuration.
This is due to the callbacks that force to stop monitoring all configured services before deploy.

As a quick workaround you may launch a `cap <DEPLOY_ENV_NAME> monit:reload` to read
the updated configuration file before issuing a full deploy.


Moreover, you can still check out [the dedicated Monit HOW-TO](HOWTO-sysops-monit) in case
you need to hand-modify or tweak each individual service configuration.

To manually intervene upon Monit and DelayedJob, you can use:

- `> cap <DEPLOY_ENV_NAME> monit:monitor` => start monitoring all the configured services
- `> cap <DEPLOY_ENV_NAME> monit:unmonitor` => stop monitoring all the configured services
- `> cap <DEPLOY_ENV_NAME> monit:reload` => reload services configuration in order to see any changes made
- `> cap <DEPLOY_ENV_NAME> monit:status` => report current monitoring status

- `> cap <DEPLOY_ENV_NAME> delayed_job:start` => start the DelayedJob process
- `> cap <DEPLOY_ENV_NAME> delayed_job:restart` => stop and then restart the DelayedJob process
- `> cap <DEPLOY_ENV_NAME> delayed_job:stop` => stop the DelayedJob process



## HOWTO: Use DelayedJob locally with queues

- In the Rails console, launch a mailer with DelayedJob (do not use #deliver):

> NewsletterMailer.delay(queue: 'mailing').data_updates_mail( @user, meeting_array )
> NewsletterMailer.delay(queue: 'mailing').application_mail( @user, contents )



### Running jobs locally

The jobs can be run anywhere, but the worker threads will keep polling the current environment's DB every 2 secs.

- There is the specific rake task that can be used to launch the workers:
    > rake jobs:work

- To launch specific queues, use the environment variable:
    > QUEUES=mailers,tasks rake jobs:work

- If you want to just run all available jobs and exit you can use:
    > rake jobs:workoff

- There are scripts to launch the worker threads too:
  Runs all available jobs and then exits
    > RAILS_ENV=production bin/delayed_job start --exit-on-complete

  ...Or to run in the foreground
    > RAILS_ENV=production bin/delayed_job run --exit-on-complete



### Monitoring jobs

- We're using a custom version of DJ-Mon, available on the same app-server as:

    http://localhost:3000/dj_mon

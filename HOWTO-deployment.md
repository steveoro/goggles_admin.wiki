## HOWTO: Deploy the Application on the remote server:

Capistrano "v. ~> 3" allows to define several configuration roles under _config/deploy_.

These files contain sensitive information and are read automatically when the **cap**
command is executed, thus they should always be _excluded_ from the public repository.
(Together with the crypto key to access remotely any AWS instance or other cloud provider.)

Always exclude the DB role when deploying because it's not currently possibile to
connect through _ssh_ to the DB Server (which is an Amazon RDS instance).



### PLEASE NOTE that the current Capistrano script will _NEVER_ do a db:rebuild_from_dump at the end of the deploy task!

  => Use the standard **`deploy`** task to deploy a new version of the app, whenever the source code changes.

For instance, execute a:
```
$ cap ocean_master deploy
```

  => Use the **`db:remote:dump_upload`** task to upload any updated data dump and _separately_ rebuild the DB from the uploaded dump file. This task allows now for intra-repo dump upload, even it is assumed to be launched from the root of the _front-end_ app that has to be deployed.

For instance, do something like this:
```
$ cap ocean_master db:remote:dump_upload from=/home/steve/Projects_AptanaS3/goggles_admin/db/dump/production.sql.bz2
```

The deploy cap script will take care of handling most of the related stuff automatically,
including toggling on & off Monit & DelayedJob.



#### Typical synopsis, step by step:

*(Refer to individual HOW-TO files for more info)*

  1. `$ cap ocean_master remote:maintenance_on`

  2. `$ cap ocean_master db:remote:sql_dump`

  3. Copy backup into repo (from local backup dir to `goggles_admin:/db/dump`)

  4. Rebuild local prod DB:

     `$ zeus rake db:rebuild_from_dump from=production to=production`

  5. Prod DB: manual DB update (toggle maintenance off, clear sessions...)

  6. Run migrations:

     `$ RAILS_ENV=production bundle exec rake db:migrate`

  7. Diff apply (when required):

     `$ zeus rake db:diff_apply`

  7.1 Store meeting invitation in production (when required). For example:

     `$ RAILS_ENV=production bundle exec rake db:store_meeting_invitation meeting_id=<meeting_id> file=<full_path_to_file> warm_up=14:15 begin=15:00 day_part=P`

  8. Commit + Push

  9. DEPLOY:

     `$ ROLES=app cap ocean_master deploy`

  10. Cache rebuild:

     `$ RAILS_ENV=production bundle exec rake cache:rebuild user_email=<user_email> user_pwd=<user_password>`


***


### Standard deploy:

The role required is just _`app`_. (No _`db`_ or _`web`_)

1. **Maintenance step**

   Toggle Maintenance mode ON (see proper HOWTO).
   It can be done in a couple of ways with Capistrano, or directly setting the
   proper flag into the production DB.

2. **Deploy step**

   Deploy the current version with Capistrano:

    `$ ROLES=app cap ocean_master deploy`

   At the end of the deployment, all db:sessions and tmp/cache will be cleared out
   automatically before the usual Apache server restart.

3. **Newslog update with Maintenance off** _(NOT USED ANYMORE)_

    Create an additional, standard news-log row to notify the users of the update:

    `$ ROLES=app cap ocean_master remote:rake`

    _(wait for console prompt)_

    `$ RAILS_ENV=production build:news_log build:maintenance mode=0`

4. **Cache rebuild step**

   Wait at least 2-4 minutes and force a cache rebuild with the dedicated local rake
   task. This will perform several remote server requests to initialize the cache
   with the most common searched pages.

   The environment must be `production` (assuming a recent dump has been rebuilt),
   so that the current users, teams and meetings can be looked-up.

   By specifying a user e-mail & password, pages behind the login wall will be
   accessed using the login API. The task will automatically perform a logout at
   the end.

   `$ RAILS_ENV=production bundle exec rake cache:rebuild user_email=<user_email> user_pwd=<user_password>`


***


### Standard deploy with assets re-compilation:

An asset is anything stored under `app/assets` and, as you should know, it needs a precompiled timestamp to be cached and retrieved correctly. Javascript and CSS files are actually compiled into single files, while graphic assets just get a timestamp useful for cache identification.

The standard, plain-vanilla deploy script, without assets precompilation commented out, invokes the precompilation upon each deploy. This can be quite tedious, even if the script itself is quite smart to recognize which assets are in need of timestamp precompilation, due to the long time required to reload the Rails environment even if the `assets:precompile` task does nothing. This is particularly excruciating when deploying on multiple servers.

The way out is to remove or comment-out the blind assets precompilation default task, and invoke the precompilation only when some of the assets have actually changed.

Simply put: launch the `remote:assets_precompile` Capistrano task at the end of each deploy in which some of the assets have changed.

Follow the same steps as the "Standard deploy", but when deploying on step 2 (see above), change the command like this:

2. **Deploy step**

   Deploy the current version with Capistrano with remote asset precompilation:

    `$ ROLES=app cap ocean_master deploy remote:assets_precompile`

The rest of the procedure is the same.

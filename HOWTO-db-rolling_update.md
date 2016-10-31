## HOWTO: do a DB data update

...Or how to perform a local *rolling update* of the production DB data with an update
on the remote Server without losing your mind.

_(This was previously called: a "rolling update". It includes also the _"DB-diff"-apply_ phase)_


### Synopsis:

The DB-data update is essentially done by a single task, `db:remote:dump_upload`. This is now done separately from app source updates, since these two aspects are now completely decoupled in the current framework.

_Before_ each data update, the DB Server needs to be put into maintenance mode to avoid any data misalignment.

After having a "frozen" DB server (in maintenance), a single task can copy locally the data to be updated (`db:remote:sql_dump`).

It is then possible to edit, adjust the data, even manually, recreate a dump and upload-it to the destination server with the `db:remote:dump_upload` task cited above, which will restart also the application and clear its cache.


***


### Phase-0: Have a list of local _DB-diffs_, having opinionated attributes.

This is only required in case we have some "DB-diffs" to be applied, either on production, development or both DBs.
These files allow & contain _reproducible_ transactions for the destination DBs. These "DB-diffs" should be:

- One or several _valid SQL_ files, each to be executed as an atomic query, without any special
  assumption, except for the order of execution, given by the filename.

- Their filename should respect the naming protocol, with a single string composed of:
   - a TimeStamp (`yyyymmddhhmm`, exactly 12 digits)
   - [`prod`|`dev`|`all`]
   - `_`
   - a short description (preferably "underscored")
   - `.sql`

- All files should be stored under the folder `(Rails.root)/db/diff.new` for them to be applied.

The "DB-diffs" should be applied using the `db:diff_apply` task, launched from the root of `goggles_admin`.
(As all "admin"-related tasks, including - especially - everything data-import related. Conversely, all deploy or Capistrano tasks can only be launched from the app root that has to be deployed.)



### Phase-1: Get the current, remote dump:

**1.1)** Set the server in maintenance mode.

>  `$ ROLES=app cap ocean_master remote:maintenance_on`

  ('ocean_master' is the current server config. name)

**1.2)** Get the dump and archive it.

>  `$ ROLES=app cap ocean_master db:remote:sql_dump`

  (Default dir is ok; it will store the timestamped dump under 'goggles.docs/backup.db/history.gold')


### Phase-2: Apply the dump locally:

**2.1)** Rebuild the local DB.
  With Zeus server running:

>  `$ zeus rake db:rebuild_from_dump from=production to=production`

  Or:

>  `$ bundle exec rake db:rebuild_from_dump from=production to=production`

**2.2)** Run any pending migration on production DB:

>  `$ RAILS_ENV=production bundle exec rake db:migrate`

  (Assuming migrations have been already executed and tested on Development DB. Do it also
   for Dev. DB, if not)

**2.3)** Re-update the DB dumps when using the **rebuild** option of the task:
  When using the option "rebuild=1" of the db:diff_apply task, remember to update
  the local dumps before invoking the task itself, since it will recreate the DBs
  from scratch before applying the diff files.
  (See also point (2.4) for more info -- currently the default is to skip the rebuild
   from the dumps)

>  `$ RAILS_ENV=production bundle exec rake db:dump`

  (This is just for production, assuming the Devel. dump is almost always up-do-date.
   But - obviously - it must be done also for the Dev. DB, if the dump it's outdated
   in structure.)
  As a safety precaution, do also a backup copy of the dump file at this stage, before
  issuing the rake task.

**2.4)** Apply the DB diffs created locally (on all DBs):
  With Zeus server running:

>  `$ zeus rake db:diff_apply`

  Or:

>   `$ bundle exec rake db:diff_apply`

  This will also move successfully applied files to the 'consumed' dir. 'diff.applied'
  and update the local production dump.

  Note that the _`db:diff_apply`_ task supports also the **rebuild** option, to force
  the initial `rebuild_from_dump` for all the involved databases. The default is to
  skip this phase, assuming the dumps are currently updated.


### Phase-3: Upload the updated dump and apply it remotely:

**3.1)** Upload the local production dump.

>    `$ ROLES=app cap ocean_master db:remote:dump_upload`

  Explanation from the output description of the command:

---8<---
```
    $ cap -D db:remote:dump_upload

    Uploads the local production recovery dump to the server and executes it.
          (By default, the dump is assumed to be stored as 'db/dump/production.sql.bz2')
    
          This will in turn:
          - upload the local, compressed production dump;
          - stop Apache
          - expand the file
          - drop the production DB
          - recreate the empty DB
          - execute the uncompressed dump file on the new, empty, production DB
          - remove the temp. unzipped file
          - start Apache
          - clear the cache (so that each cached page will receive new data)
    
          This remote Capistrano task may prove useful each time a production dump has
          been updated locally but a new release of the app has not been scheduled for
          a while.
    
          *(The alternative method to upload a recovery dump is to use the other*
           *similar task 'db:remote:retrieve_and_rebuild_db', which WGETs the dump*
           *directly from its copy pushed on the 'goggles_admin' repo.)*
    
    Options:
          [from=any_full_path_to_sql_bz2_file|<'(Rails.root)/db/dump/production.sql.bz2'>]

```
---8<---


**3.2)** Exit from maintenance mode (unless the dump was already edited to be out-of-maintenance).

>  `$ ROLES=app cap ocean remote:maintenance_off`


**3.3)** Cache rebuild:

>   `$ RAILS_ENV=production bundle exec rake cache:rebuild user_email=<user_email> user_pwd=<user_password>`


Eventually, run a dedicated news-feed task if the data-update requires generating any status
update for the users.

# HOWTO: supporting Rails (Rake) tasks

### References

- [Rails command line and Rake](http://guides.rubyonrails.org/command_line.html)


All rake tasks should be invoked from the root of the `goggles_admin` project. We'll use this project as main maintenance context and to store all data updates serialized on the repo (called _"DB diffs"_ throughout the framework).

(This is the suggested approach. Although, it is also possible to lauch them even from the _core_ engine, prefixing each task name with the namespace `app:`, or from the main client project using their names as it is for most of the enlisted tasks. The tasks will run out of the `admin` context flawlessly but only if certain conditions are met - like the existance of a specific DB dump in a required folder structure.)


## `JOBS` (ActiveJob additional utilies)

Beside the standard `jobs:clear`, `jobs:work` (start a background process for job queue checking
and keep it polling), `jobs:workoff` (start a background process for job queue clearing
and then exit) and `jobs:check[max_age]` (launch a process for job queue checking and exit with error status
if any jobs older than max_age seconds haven't been attempted yet), we added a simple,
dedicated status report:

```
  > rails jobs:status
```

The queue backend is DelayedJob and most of the actual process management actions
(start/stop/restart) should be done typically using the dedicated `bin/delayed_job` bash command,
which supports also command line arguments for specifying the queue involved.



## `DB` (Database maintenance)

This namespace includes all maintenance tasks related to _GogglesCore_ models
and database backup/restore operations.

These tasks will assume and check the existance of a specific directory structure:

```
    parent (anything, for ex.: "projects")
       |
       |
       +--> "goggles_admin"
       |        |
       |        +--> "db"
       |              |
       |              +--> "diff.applied"   (DB diffs already applied)
       |              +--> "diff.new"       (DB diffs _yet_ to be applied)
       |              +--> "dump"           (current DB dumps, for quick rebuild)
       |
       +--> "goggles.docs" (dedicated folder for framework docs)
                |
                +--> "backup.db"            (folder for DB local archival)
                |       |
                |       +--> "history.gold" (timestamped backups)
                +--> "backup.log"           (folder for Logs local archival)
```

`goggles.docs` and all it's required subdirectories will be created automatically
when not found during the execution of any task that is declared to be dependent
upon the `:check_needed_dirs` task.

The list of `NEEDED_DIRS` is defined in `goggles_core:/lib/tasks/core_00_constants.rake`.
(The peculiar name forces the module to be loaded first among the rake tasks.)



### Task `db:dump`

Creates a bzipped SQL dump of the current DB for later restore.

The resulting file does not have any DB user/grants info.
The file is stored as '`DB_DUMP_DIR`/`Rails.env`.sql.bz2'.

DB dumps have the same name as current environment and are considered as "current".
Moreover, a DB dump can be quickly restored using the dedicated rake task `db:rebuild_from_dump`.

##### Example:

Dumping a (normal) development DB, with Zeus running in the background:

```
  $ zeus rake db:dump
```

Without Zeus:

```
  $ bundle exec rails db:dump
```

Dumping a production DB (Zeus does not work with production DBs):

```
  $ RAILS_ENV=production bundle exec rails db:dump
```



### Task `sql:dump`

Similarly to `db:dump`, this task creates a timestamped, bzipped, SQL dump of
the current environment's DB, ready for archival, storing the resulting file
under the predefined DB backup directory.

The resulting file does not have any DB user/grants info.
The file is stored as '`DB_DUMP_DIR`/`Rails.env`.sql.bz2'.



### Task `db:rebuild_from_dump`

Recreates the current DB from a recovery dump created with `db:dump` (and stored under `/db/dump`).

##### Options:

  - `from`: source DB environment for the dump (default: `Rails.env`).
  - `to`: destination DB environment for the dump (default: `Rails.env`);
         (`production`|`development`|`test`|`staging`...)

##### Example:

Running with Zeus, launched on localhost and using a production database name
different from the default ('goggles'):

```
    $ zeus rake db:rebuild_from_dump \
      from=production to=production DB_PRODUCTION_NAME=my_prod_db_name
```



### Task `db:clone_to_test`

Clones the current environment's database to the test DB. (It dumps the DB pointed to by the current environment and uses that dump to recreate from scratch the test DB.)



### Task `db:reset`

Erases the current DB and recreates an empty DB with the same name.
This is an overridden implementation of the original Rails' `db:reset`, performed by low-level SQL statements.



### Task `db:diff_apply`

Applies all the diff-SQL files found under `db/diff.new`.
All the successfully applied diffs will be moved under `db/diff.applied`, waiting
to be historicized locally (and then manually removed from the repository).

The diff filename is assumed to be in the format:

    <timestamp><type>_<description>.sql

The description is ignored.
If the _type_ contains the text `prod` or `dev`, the diff is assumed to be applied
only to the corresponding DB dump. Any other text (such as `all`) implies that the
diff file must be executed in all the databases.

The task then compiles the list of the involved databases and rebuilds them from
the corresponding available recovery dump from the repository.
(It assumes the available dump is the lastest and correct version available.)

Afterwards, for each modified database a `db:dump` will be invoked, to automatically
update the recovery dump if all the diff executions have been flawless.

If the development database has been modified, a `db:clone_to_test` will be executed
at the end to ensure that also the test DB is up-to-date.


##### Options:

    - `rebuild`: [<0>|1]

When rebuild is set to `1` the _rebuild phase_ for the DBs (using `db:rebuild_from_dump`) is executed at the beginning
of the task. The default is to skip it, assuming both DBs are currently ready for the
execution of the task.

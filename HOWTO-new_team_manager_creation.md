## HOWTO: New Team-Manager creation

Team-Managers are users enabled to:

- edit lap-times ("passages") for a specific team affiliation (for all the corresponding meeting results);
- create new meeting reservations (both for ind. events & relays, for all the swimmers/badges of a specific team affiliation);
- tag meetings or swimmers as "favourites" for the whole team (affiliation).


### Synopsis:

To enable an existing user a Team-Manager for all his/her team(s) affiliations, use the
dedicated rake task `db:team_manager` running on the target environment in the `Admin` project root.


### Running the task

The task  will create a _DB-diff_ SQL file, valid for DB synchronization in the currently specified (or overridden) log dir.

Keep in mind that the user may *not* exist on _both_ production and development DBs, especially for new users.

In the task is run without the `persist=1` parameter, the output diff file will be created anyway, but with an _"all"_ prefix, in order for the diff file to be execute on _both_ environment DBs.

Thus, it's imperative to rename the output diff file properly, in order to reflect _where_ the changes are actually required.


#### Example

A user named "johnny@whatever.org" requires for him the team-manager status update.
The user exists only on the production DB.

Inside the _Admin_ project root dir, simply run:


```
$ RAILS_ENV=production rake db:team_manager email=johnny@whatever.org
```

The rake task will create the _DB-diff_ file in the output/log directory.
Move it to (Admin project's) `db/diff.new` in order to be applied upon the next `db:diff_apply` execution.
Rename it with a _"prod"_ prefix instead of _"all"_ in order to be applied just on the _production_ DB.

For more info:

`$ zeus rake -D db:team_manager`

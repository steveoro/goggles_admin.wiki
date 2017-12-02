## HOWTO: Store text files into dedicated _text_ columns on the DB:

### Convert any .doc file to HTML with OpenOffice/LibreOffice:
From bash shell or any other prompt, assuming the file 'inv20141130csiprova1.doc'
is under current directory:

```
$> soffice --headless --convert-to html:"XHTML Writer File" ./inv20141130csiprova1.doc
```


### Store an (X)HTML file of a _Meeting.invitation_ (a.k.a. 'Manifest file'):

Use the rake task **db:store_meeting_manifest**:

  With Zeus server running (only for development DB):

```
$> zeus rake db:store_meeting_manifest meeting_id=<meeting_id> file=<path_to_file> warm_up=<warm_up_time_as_string> begin=<begin_time_as_string>
```

  Or:

```
$> bundle exec rake db:store_meeting_manifest meeting_id=<meeting_id> file=<path_to_file> warm_up=<warm_up_time_as_string> begin=<begin_time_as_string>
```

For the remote upload of meeting invitations/manifests, use the dedicated `cap` task `remote:db_store_manifest`.
Example:

```
$> ROLES=app cap ocean_master remote:db_store_manifest meeting_id=17102 file=<PATH_TO_FILE>/inv20180114csiprova2.html warm_up='14:15' begin='15:00'
```

This does almost everything in one step directly on the remote server, given an already (locally existing and) converted (X)HTML invitation/manifest file.


For more info:
```
$> cap -D remote:db_store_manifest
```


### Store an (X)HTML file of a _Season.rules_:

Use the `rake` task **db:store_season_rules**.

With Zeus server running, launch:

```
$> zeus rake db:store_season_rules season_id=<season_id> file=<path_to_file>
```

  Or:

```
$> bundle exec rake db:store_season_rules season_id=<season_id> file=<path_to_file>
```

This task is currently available only as a _local_ `rake` task for the _Main_ app. It can be launched on the remote _production_ server only using the _remote rake_ `cap` task.

The season rules file must be copied on the remote server using a plain old `scp` bash command.
For instance, use something like this:

```
$> scp <local_fullpath_to_source_season_rules_file_name> root@<REMOTE_IP>:~
$> ROLES=app cap remote:rake 'db:store_season_rules season_id=<season_id> file=/root/<season_rules_file_name>'
```

(At least until we make a more standardized process.)

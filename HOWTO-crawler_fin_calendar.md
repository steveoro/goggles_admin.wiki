## HOWTO: crawler:fin_calendar

The FIN Federation currently has an online calendar that can be crawled with 3
dedicated _admin_ rake tasks, in order to copy any changes to it into a local
database copy of the Calendar itself (_step 1_).
The local copy of the calendar, serialized into a dedicated DB table, is then
used to (re-)create, update or disable any Meeting of the database accordingly.
(_steps 2 & 3_)

Specifically, the first task will browse the web and clone or synchronize to the local
database the copy of the calendar and report at the end anything that has changed.

The second task will just download all remote data pages (all meetings manifest files,
all the entry lists found and any results data file, in whatever order they are available),
storing them into a dedicated folder.

The third task will parse and recreate all the local calendar setup into the proper
DB entities data structures. Missing meetings (and subentities) will be created,
changed meetings will be updated and cancelled meetings will be either disabled or
destroyed, according to the parameters.
(The non-destructive default is to simply disable any cancelled meeting.)

Each step will generate several dedicated log files and _DB-diff_ files that can
be subsequently applied on a remote (production) copy of the Database.

There is no rollback feature for the steps: to undo the changes, recreate from a
previous build the whole database.

At the end, remember to copy the generated _DB-diff_ files into the `db/diff.new` folder
of the `Admin` project if the changes have to be persisted on the remote production DB
during the _data-deploy_ procedure.



### STEP #1: "Calendar refresh"

This step crawls the web to retrieve/update the current FIN Championship CALENDAR
setup for the current season or for an already finished one.

Currently supported seasons IDs: 122, 132, 142, 152, 162 and on.

This step can be run quite frequently (even daily or more) in order to automatically
detect remote changes in the calendar.


Command:

```
> zeus rake crawler:fin_calendar_step1 \
            [season_id=Season_id|<162>] [user_id=<1>] [output_path=<OUTPUT_PATH>]
```

#### Parameters:

  - 'season_id':      the ID of the FIN season to be crawled.
                      (Currently supported seasons: 122, 132, 142, 152, 162, ...)

  - 'user_id':        the default user_id for the admin performing this action
                      (defaults to 1).




### STEP #2: "Data extraction"

This step retrieves all Manifest and Result data files found at the URL links stored
in the dedicated DB columns of the fin_calendars setup data table (for the current season only).

This step should be run only if there are any changes detected from the _step 1_.

_Note that this task supports also the `row_id` parameter, in order to process a single Calendar row that has changed._

Command:

```
> zeus rake crawler:fin_calendar_step2 \
             [ [season_id=Season_id|<162>] | [row_id=FIN_Calendar_row_id] ] \
             [user_id=<1>] [use_files=<false>|true] [output_path=<OUTPUT_PATH>]
```

#### Parameters:

  - 'season_id':      the ID of the FIN season to be crawled.
                      (Currently supported seasons: 122, 132, 142, 152, 162, ...)

  - 'row_id':         the specific row ID of the *single* FIN calendar row
                      to be processed. Overrides and takes precedence over the
                      season_id parameter. (Useful to debug specific cases.)

  - 'user_id':        the default user_id for the admin performing this action
                      (defaults to 1).

  - 'use_files':      set this to 'true' (or '1' - default is false) to skip the
                      remote download and local overwrite of the files linked by
                      the current calendar row.
                      This will assume that the files are already existing under
                      the 'output_path' and are considered to be ok.
                      This flag is mainly useful for the re-processing of calendar
                      rows for program extraction.

  - 'output_path':    the path where the files will be stored after the crawling.



### STEP #3: "Parse & Meetings update"

This step scans and parses the dedicated DB text-type columns of the fin_calendars
setup data table (for the current season only) in order to extract the current meeting
session dates and meeting programs as they are defined in the manifest text of each
meeting.

The resulting meeting program parsed from the manifest files (processed during _step 2_)
will be used to recreate the Meeting entities data structure.

This step should be run only if there are any changes detected from the _step 1_ or
if the program parsing of the Calendar for any reason needs to be re-done.

_Note that this task supports also the `row_id` parameter, in order to process a single Calendar row that has changed._

Command:

```
> zeus rake crawler:fin_calendar_step3 \
             [ [season_id=Season_id|<162>] | [row_id=FIN_Calendar_row_id] ] \
             [user_id=<1>] [geocode=<false>|true] \
             [api_key=Geocode_Google_Maps_API_Key] \
             [skip_acquired=false|<true>] [disable=false|<true>] \
             [output_path=<OUTPUT_PATH>] [honor_single_update=false|<true>]
```

#### Parameters:

  - 'season_id':      the ID of the FIN season to be crawled.
                      (Currently supported seasons: 122, 132, 142, 152, 162, ...)

  - 'row_id':         the specific row ID of the *single* FIN calendar row
                      to be processed. Overrides and takes precedence over the
                      season_id parameter. (Useful to debug specific cases.)

  - 'user_id':        the default user_id for the admin performing this action
                      (defaults to 1).

  - 'geocode':        set this to 'true' (or '1') to force the Geo-coding of each City.

  - 'api_key':        the GoogleMaps Geocode API key

  - 'skip_acquired':  set this to 'false' to force the update of every meeting found.

  - 'disable':        set this to 'false' to DESTROY a meeting instead of disabling it
                      during the clean-up phase at the end.
                      Meetings flagged as "disabled" won't be deleted at the next
                      clean-up phase, even if the 'disable' option as been set OFF.

  - 'output_path':    the path where the files will be stored after the crawling.

  - 'honor_single_update':  when 'true' (default) every Pool or City gets updated
                      at most a single time every run or every 30 minutes, depending
                      on which occurs first.

                      This is useful to ignore apparent subsequent changes found
                      when looping amongst all the rows of a calendar. Since
                      all values take origin from hand-written data, for instance,
                      a pool address may be found written in several different ways
                      even though all referring to the same address.

                      With the default on, an update to a Pool or City row found
                      having different values will be allowed only if the row itself
                      will be found +updated_on+ more than 30 minutes ago. (This is
                      the default timeout for the "single-update" feature.)

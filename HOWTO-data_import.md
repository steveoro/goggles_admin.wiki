## HOWTO: data-import steps ##

### Pre data-import: ###
- Make sure the DB dumps are updated and rebuild the DBs from their dump files:

  `> zeus rake db:rebuild_from_dump db:clone_to_test`

  `> zeus rake db:rebuild_from_dump from=production to=production`

- Download the updated FIN calendar and data files:

  `> zeus rake crawler:fin_calendar_step1`

  `> zeus rake crawler:fin_calendar_step2`


### Data-import: ###
- Launch and browse to [Local Admin server](http://0.0.0.0:3000/)
    - select one among the downloaded and updated results files
    - do the team name analysis manual check if required
    - do the swimmer name analysis manual check if required
    - phase 2: check result pages, relay & team scores & commit if ok

- keep track of committed meeting id message reported at the end, and paste it into `goggles_admin/docs/TODO-fb.txt` and `goggles_admin/docs/TODO-twitter.txt` for later "social posting" of the updated results.

- Integrity check:

  `> zeus rake db:check_dup_badges`

  `> zeus rake db:check_validations`

- additional check:
  (*TODO/WARNING*: this will alter the current DB without creating diff files!
   Use only in case of actual errors!)

  `> zeus rake db:check_dup_events meeting_ids=<meeting_id1, ...>`


### Post data-import: ###
- `> zeus rake dataimport:news_log meeting_ids=<meeting_id1, ...> custom_msg="any msg"`

  (this will also add to the script: clear sessions, articles, maintenance mode
   OFF, and a new article with the data update news)

- `> zeus rake db:update_records meeting_ids=<meeting1_id>[,<meeting2_id>,...]`

  (this may take several minutes to complete)

- `> zeus rake db:goggle_cup goggle_cup=<cup_id> meeting=<meeting_id>`

  => *DO THIS AFTER EACH NEW MEETING WITH RESULTS:*
    - 1 time for Dev DB:
    - 1 time for Prod DB;

- *1)* IF data-import _CSI_:

  - `> zeus rake db:meeting_team_scores meeting=<meeting_id>`

    => *DO THIS AFTER EACH NEW MEETING WITH RESULTS:*
      - 1 time for Dev DB:
      - 1 time for Prod DB;

  - This will update the goggle_cup with ID 9 (2015):

    - `> zeus rake db:goggle_cup goggle_cup=9`
      ...or...
      `> RAILS_ENV=production bundle exec rake db:goggle_cup goggle_cup=9`


- *2)* IF data-import _FIN_:
  - Update Team Best scores (TTB Scan)

  - Personal Best scores (Personal Best scan)


- *3)* IF end of season:
  _(Not sure about this:)_

  `> zeus rake  db:save_season_team_ranking season_ids=<id_1, ...>`

- `zeus rake db:dump`

- move all sql diff files from /log to db/diff.new

- commit & push

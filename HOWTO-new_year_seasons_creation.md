## HOWTO: create new year seasons:

This is what it is needed to recreate a new seasons at the beginning of each sporting year.

At the moment we will only consider FIN and CSI Championships-type Seasons.
We will also track the "goggle-cups" internal championships too.
Each step will generate a dedicated SQL/diff dump file that has to be applied to the production dump.

### Steps:

#### _FIN Championship_

If the FIN Calendar is in synch, *auto* mode can be used. Otherwise, proceed manually.

_*Auto mode:*_

Use the dedicated `crawler:fin_calendar_stepX` tasks to keep the FIN Calendar in synch with the remote version stored on the Federation website. (See [HOWTO: crawler/FIN Calendar](HOWTO-crawler_fin_calendar))

_*Manual mode:*_

- Clone a similar old season using the dedicated rake task
- Create/update the base/reference timings table `time_standards` manually (this is the only possible way at the moment, since the data source comes from a PDF file)
- Update manually the meetings calendar, editing all the Meeting-related information on the database (same as above, this is the only way at the moment).


#### _CSI Championship_

- Clone a similar old season using the dedicated rake task
- Create/update the base/reference timings table `time_standards` with the dedicated rake task (check it before using it, since each year the Championship details are renegotiated).
- Remember to always review data manually, due to changing regulations.


#### _Goggle-Cup:_ Team 'CSI Ober Ferrari' (Ober-Cup)

- Create/update the base/reference timings table `goggle_cup_standards` with the dedicated rake task (check it before using it, since each year the Championship details are renegotiated).
- Create/update manually new year badges to enable data reference inside each Team radio pages.

All tasks have a yearly frequence and thus prone to failures and surprises from year to year. :confused:
All base times are currently managed by Leega using various spreadsheets, macros and stuff like that.


***


#### *_TODO_*

In the future, we surely need some kind of relationship with someone who's managing a FIN Database in order to exchange more data.

**THIS WIKI REFERS ONLY TO LEGACY VERSIONS 6 AND BELOW**

:arrow_right: _PLEASE REFER TO [Current GogglesDB Wiki](https://github.com/steveoro/goggles_db/wiki) for versions 7+_ :arrow_left:

# Index

Goggles framework Wiki components:

- [Core engine README](https://github.com/steveoro/goggles_core/blob/master/README.md)
- [Main client app README](https://github.com/steveoro/goggles/blob/master/README.md)
- [Admin app README](https://github.com/steveoro/goggles_admin/blob/master/README.md)



## Dev-related HOW-TOs:

- [Framework project architecture](HOWTO-dev-framework_architecture) provides a bird's eye view of the whole framework and its repos.
- [Generic Dev & TDD environment setup](HOWTO-dev-generic_dev_environment) covers basic set-up and workflow for contributing developers.
- [Git usage](HOWTO-dev-git) enlists some of the most common usages for git, as well as some more difficult to remember.
- [Ruby version Manager, RVM](HOWTO-dev-RVM), because managing different projects and repos without a version manager would be really messy.
- [Guard & Spring or Zeus setup and usage](HOWTO-dev-Guard_and_Zeus), which together allow a quick, continuous running suite of tests/specs in the background.
- [Supporting Rails tasks](HOWTO-dev-rake) describes some of the additional rake/rails tasks that we use for internal management automation.


### Admin / Maintenance:

- _Main client web-app_
    - **[Maintenance mode toggle](HOWTO-maintenance)**
    - **[Deploy (recurrent)](HOWTO-deployment)**, _updated: 2018-08-07_
    - **[Data-Deploy (auto + manual)](HOWTO-db-rolling_update)**, _updated: 2017-02-22_
    - [Use DelayedJob w/ Monit checking](HOWTO-delayed_jobs), _updated: 2018-08-07_

- _Data-update recurrent jobs_
    - [FIN Calendar](HOWTO-crawler_fin_calendar)
    - ['Team-manager enable' task for an existing user](HOWTO-new_team_manager_creation), _updated: 2017-01-24_
    - [New academic year/seasons creation](HOWTO-new_year_seasons_creation)
    - [Store text files and meeting invitations into dedicated DB fields](HOWTO-store_text_files_in_DB_fields), _updated: 2017-12-02_
    - **[Data-import](HOWTO-data_import)**, _updated: 2017-06-11_
    - [Compute "50-special" ranking for CSI Championship](HOWTO-calculate_50special_ranking) (_OBSOLETE_)
    - [Update "Goggle-Cup" data](HOWTO-update_goggle_cup)



## Low-level stuff:

- [A collection of useful DB queries](HOWTO-db_queries)
- [Gather/dump remote UGC "daily diffs"](HOWTO-db-remote_daily_diff_dump) (_OBSOLETE_)
- [Manual UGC/DB-diff apply](HOWTO-db-manual_diffs_apply) (_OBSOLETE_)



## SysOps / DevOps-related HOW-TOs:

- [Crontab setup](HOWTO-sysops-crontab)
- [SSH keys setup](HOWTO-sysops-ssh_keys)
- [GPG keys setup](HOWTO-sysops-gpg_keys)
- [Log analysis](HOWTO-sysops-log_analysis)
- [SSL certificate setup](HOWTO-sysops-SSL_server_setup)

 _WARNING: MOST OF THE STUFF DOWN BELOW NEEDS AN UPDATE. RE-CHECK INFO SOURCES AND UPDATE IT_

- [Full server setup](HOWTO-sysops-step_by_step_full_server_setup), step-by-step guide
    1. installation ["essentials"](HOWTO-sysops-server_setup_step_01)
    2. set-up for [SSH password-less access](HOWTO-sysops-server_setup_step_02)
        2.1. [GitHub SSH key-based access](HOWTO-sysops-server_setup_step_02_1)
    3. [Mailer config (_Postfix_)](HOWTO-sysops-server_setup_step_03)
    4. [Web server (_Apache2_) config](HOWTO-sysops-step_by_step_full_server_setup#apache2)
    5. MySQL setup & configuration _(TODO/UPDATE)_
    6. [_RVM_ install & config](HOWTO-sysops-server_setup_step_06)
    7. [_Passenger_ install & config](HOWTO-sysops-server_setup_step_07) (as actual app server)
    8. ["Cold" deploy, recurrent deploys & "finishing touches"](HOWTO-sysops-step_by_step_full_server_setup#cold_deploy)
    9. [Crontab, recurrent job setup](HOWTO-sysops-crontab)
   10. [Monit, process monitoring](HOWTO-sysops-monit), _updated: 2018-08-07_



## SysOps / misc / additional topics:

- [NVM, NodeJS & YARN install & setup](HOWTO-sysops-install_setup_NVM_Node_YARN)

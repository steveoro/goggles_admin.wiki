# HOWTO: deploy Web App

Deploys are scripted with Capistrano (3.4+).

For first-time deploys, check out the [step-by-step server setup guide](HOWTO-sysops-step_by_step_full_server_setup).


## Recurrent deploys

The current script performs assets precompilation on the remote server.

Commit & push the changes to the repo before starting the actual deploy.
After everything has been pushed, to deploy a "production" server do simply a:
`
    $ ROLES=app cap production deploy
`

Substitute "production" with "staging" or "demo" or anything else, according to the named context of deploy.

For a list of supported & configured possible deploys, check out the contents of the directory `config/deploy`, which is obviously distributed/given by-hand-only by the head of the staff.
Any additional deploy configuration should be created & distributed only this way due to the sensible data contained therein.

# HOWTO: Project/Framework architecture, version 6+

## Bird's eye view

The _main_ client web app using the 6.0+ framework is modularized into a Rails app with different specialized engines.
Currently, all the models and the authentication is stubbed inside the _core_ engine (project `goggles_core`).

There are 2 web-apps available: 

1. **Main client front-end** used to check results and progress (project `goggles`)
2. **Admin** interface (project `goggles_admin`), which should be installed and run only locally (behind a firewall), due to security reasons.

Both are Rails app and need a running MySql DB instance, either locally, for development and testing, or remotely, with a production-ready database.

The only "extra" model for the framework is the `Admin`, which is defined and available only inside the _admin web-app_.

The API routes are all stored inside the main client web-app (`goggles`), reachable with semantically versioned API routes ('/api/version/controller/action').
The APIs are documented [here](http://http://docs.gogglesapi.apiary.io/#). _*TO BE UPDATED*_


_(@2016.10)_


![struct 5.0+](images/framework_structure-60.png)


- **Core engine**: main models and classes, strategies, decorators, spec factories and core support tasks; this mounts also the authorization engine (Devise), used also by all the other engines of the application.

- **API engine**: holds all the API services, including token-based authentication

- **(Client) Web app**: main web client / front-end.

- **Admin web app**: admin interface for managing the database and importing new data sets.


***


## Projects and Gemsets

Each part/module of the framework is divided into separate and dedicated GitHub repositories (projects).

- **_`goggles_core`_**: hosts the all the models, strategies, decorators and core architecture in general.
- **_`goggles`_**: hosts the actual development/staging/deployment web app. Please use dedicated branches during development, before merging to `master` branch.
- **_`goggles_admin`_**: hosts the admin web interface app; to be used/installed only locally.

Main branches:

- Branch `master` => latest "stable" release.
- Branch `rails5` => Rails5/Bootstrap3 implementation.
- Branch `rails3` => Rails3/Bootstrap2 implementation.

We use [RVM](HOWTO-dev-RVM) as Ruby version manager. Each sub-project is already configured with its gemset by RVM.

Main gemsets automatically selected by `RVM` by changing to the project's root directory:

- *`ruby-2.3.1@goggles-3.00`* => latest Rails5 implementations (branch `rails5`).
- `ruby-2.3.1@goggles-2.00` => pre-Bootstrap3 implementations (branch `rails3`).
- `ruby-1.9.3-p545@goggles-1.00` => legacy gemset; not to be used anymore.


***


## Models

All models are stored in a "simple", _non-namespaced Rails Engine_, so they can be referenced with their simple name (that is, `User`, instead of `GogglesCore::User`).

Check out the following schema for a glimpse of all the main entities.

_(@2016.10)_

![models](images/models.png)

_TODO: IMAGE STILL MISSING_


***


## Controllers (_Main_ Client)

Sign-in & sign-up is managed by [Devise](https://github.com/plataformatec/devise).
The front-end functionalities are currently divided into these main controllers:

- `home`: main landing actions
- `socials`: handles user association with a swimmer, swimmer confirmations, befriending, blocking and such.
- `meetings`: meeting search and show, stats and dedicated views
- `championships`: current championships views, stats and dedicated views

- `swimmers`: swimmer search, radio/ID page, individual stats and views
- `teams`: team search, radio/ID page, team stats and views
- `records`: specialized searches, by season, by team or by athlete

- `misc`: score/target computation, swimmer matches
- `swimming_pools`: search & show
- `swimming_pools_reviews`: search & CRU(D); review upvote/downvote

- `exercises`: JSON listing
- `trainings`: CRUD (behind authorization)
- `user_trainings`: CRUD (behind authorization)
- `user_training_stories`: CRUD (behind authorization)

Some, but not all, have a corresponding API controller that responds mainly with JSON replies.
All the API endpoints are sematically versioned: `api/v<VERSION_NUM>/<CONTROLLER_NAME>`.

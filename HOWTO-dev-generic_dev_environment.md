# HOWTO: generic Dev environment

This document describes the typical working environment for any contributing developer and the expected work-flow.


## Most up-to-date Reference:

- [Install Rails on Ubuntu](https://gorails.com/setup/ubuntu/18.10)


## Setup Checklist

The typical Dev machine is a Linux box connected to the net, with the latest version of Git, capable of SSH'ing for remote access (push to GitHub repos) and compiling sources using the development packages required by the projects' bundle rebuild (whenever needed).

To have a usable and configured machine you need these steps:


*1.* Your favorite editor / IDE. Steve personally recommends either [Aptana Studio](http://www.aptana.com/products/studio3/download.html) or [Atom](https://atom.io/). But even Vim can work flawlessly. [(Vim for Rubist)](https://masteruby.github.io/productivity-booster/2014/05/02/vim-plugins-for-ruby.html#.U8_Sb6YQ8xs)

*2.* Install `git-lfs` to handle large files directly from [this .gz file](https://github.com/git-lfs/git-lfs/releases/download/v2.4.2/git-lfs-linux-amd64-2.4.2.tar.gz).

*2.1* To install `git-lfs`, run with root privileges the install script in the downloaded file: `$> sudo ./install.sh`

*2.2* Run `$> git lfs install` to actually install the additional git client. For more info: [here: offical page](https://git-lfs.github.com/), [here: docs](https://github.com/git-lfs/git-lfs/tree/master/docs) or [here: video intro](https://www.youtube.com/watch?v=uLR1RNqJ1Mw).

*3.* Install MariaDB or MySQL from your chosen distro packaging solution. (This depends on your distro.)

*4.* Install [RVM, for managing multiple Ruby bundles](HOWTO-dev-RVM)

*5.* Install [Zeus + Guard](HOWTO-dev-Guard_and_Zeus)

*6.* Check-out/clone the repo for each project. Open a console in a parent dir (e.g. `projects`) that will hold all the required projects, and type: `git clone <REPO_URL>`

*7.* `cd` to project directory, so that RVM will automatically select the correct bundle for the current console

*8.* Remember to launch any task or related activity directly from the project root (`zeus start`, `./runguard`, ...)


Each project has its own configuration. Hidden files will tell RVM which version of Ruby & which set of gems needs to be used.

A single (sufficiently powerful) machine configured this way, can easily run one instance of Zeus & Guard for each project, while a unique MySql DB server waits for connections also running in the background.


***


## TDD / BDD work-flow

We use RSpec as main testing framework.

Installation for RSpec is bundle-driven, so, as long as the project directory is cloned, the bundle is updated and the Zeus server is running flawlessly, all specs should result executable.

The Zeus + Guard installation allows to test continuously while writing the specs and its associated code.
Zeus pre-loads all the development & test environment to allow the quick execution of any rails & rake command.
Guard simply watches for the files modified under the directories for which is told to watch for, and immediately launches the corresponding test whenever the file changes.

Refer to [Guard & Zeus setup and usage](HOWTO-dev-Guard_and_Zeus) for more info.

The typical development flow should be:

1. Write the specs describing _the code you wish you had_.
2. See the specs fail in the Guard console (running as soon as you hit "save file").
3. Write the code to make the specs pass.
4. Goto (1) until "profit". :smile:

#### Step-by-step best-practice workflow on an already configured machine

0. (make sure mysql server is up and running, when in doubt;)
1. open another console and `cd` to the project root;
2. wait for the bundle to update/check itself;
3. when in doubt, type a `$ rvm list gemsets` to verify that the gemset currently pointed to is the correct one;
4. launch `$ zeus start` and leave the console open;
5. open another console in the same directory; type a `$ cd .` if you don't see the bundle loading;
6. launch `$ ./runguard` and leave the console open;
7. open and setup another console in the same project directory, ready to accept any rake task that you may need to execute;
8. start coding with your favorite editor. :construction_worker:

#### Best-practices

- _Always_ code with a console in background running guard as above, so that the code gets tested as soon as you write it.
- Remember to do a `git pull` before starting a new coding session.
- Commit early, commit often.
- Possibly, _NEVER_ commit with _failing_ specs. Investigate the issue before committing and disable the test only if you really, really have to commit anyway. We currently don't have a Continuous Integration server, so this is not imperative, but this would be adamant in case we'd be able to set-up one in the immediate future.


Keep in mind that, although most of the Rails stuff gets refreshed inside Zeus, when modifying certain start-up files (`config/*`, `lib/*`, ...) a full cold-restart of the Zeus server may be required indeed to reflect the changes. In this case, simply hit `CTRL-C` and do a `$ zeus start` again. Guard doesn't bother if zeus is stopped, as long as guard isn't examining any file.


#### Reference:

- [RSpec docs](https://www.relishapp.com/rspec/)
- [Rails Guides on testing](http://guides.rubyonrails.org/testing.html)
- [Better Specs](http://betterspecs.org/)
- [Sensible tests for happiness](http://fredwu.me/post/59395419899/writing-sensible-tests-for-happiness)
- [Testing w/ RSpec and FactoryGirl: Model specs](http://everydayrails.com/2012/03/19/testing-series-rspec-models-factory-girl.html)
- [Testing w/ RSpec and FactoryGirl: Controller specs](http://everydayrails.com/2012/04/07/testing-series-rspec-controllers.html)
- [Testing w/ RSpec and FactoryGirl: Requests specs](http://everydayrails.com/2012/04/24/testing-series-rspec-requests.html)

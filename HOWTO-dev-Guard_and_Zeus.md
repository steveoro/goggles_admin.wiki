# HOWTO: install & configure Guard & Spring or Zeus (for older branches)

### References

- [Guard](https://github.com/guard/guard#readme)
- [Spring](https://github.com/rails/spring)
- [Zeus](https://github.com/burke/zeus)
- [A blog post on some config tips for Guard+Zeus](http://nepalonrails.com/blog/2013/10/setting-rails-engine-with-rspec-guard-and-zeus)
- [Creating an Engine with Guard, Zeus & RSpec](http://www.sentia.com.au/blog/rails-engines-rspec-zeus-and-guard)


### Synopsis

Guard allows local "continuous integration", checking for file changes and re-running related specs. It is similar but extremely more powerful when compared to Autotest.

Zeus is a Rails pre-loader, needed for quick re-runs of any test suite or rake task when using Rails <= 5.

Since the upgrade to Rails 5.1 we don't use Zeus locally anymore but we have moved to Spring, which works similarly to Zeus and comes pre-packaged and pre-configured with any new Rails project.


### Quick usage (Spring)

Assuming the bundle is complete, with Spring nothing needs to be installed locally.

Spring is launched automatically by Guard. The current Guardfile version is configured to only run `rspec` commands using Spring (_not_ Zeus).
Every sub-project has a 'runguard' script file to launch guard. Open a console and simply type:

`$ ./runguard`

Guard will remain active and watching for all the files enlisted by the configuration inside the Guardfile.

All sub-projects have already been configured with a custom Guardfile that defines which directories and files are to be watched for modifications. Rarely the Guardfile needs to be edited.

Hitting ENTER on the Guard console will re-launch all the test suite.
To display a list of commands, type `help` on the Guard prompt. Type `reset` to reset current Guard status. Type `exit` to quit Guard.


#### Current Guardfiles

- [Core engine Guardfile](https://github.com/steveoro/goggles_core/blob/master/Guardfile)
- [Main Client Guardfile](https://github.com/steveoro/goggles/blob/master/Guardfile)
- [Admin Client Guardfile](https://github.com/steveoro/goggles_admin/blob/master/Guardfile)


### Install & usage (Zeus only) _OBSOLETE_

The following info, although subseeded by the latest updates, remains valid when working with older branches of the project, specifically the ones regarding Rails 5.0-only versions of the apps.

Zeus must be installed locally (not inside the Gemfile or the gem specs):

`$ gem install zeus`

Open a console and start zeus with:

`$ zeus start`

Zeus will keep running in the console as long as the console is kept alive or CTRL-C is pressed.

Every sub-project has a 'runguard' script file to launch guard. After Zeus has been started, open other console and simply type:

`$ ./runguard`

Guard will remain active and watching for all the files enlisted by the configuration inside the Guardfile.

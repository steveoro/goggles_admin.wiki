# HOWTO: install & configure Guard & Zeus

### References

- [Guard](https://github.com/guard/guard#readme)
- [Zeus](https://github.com/burke/zeus)
- [A blog post on some config tips for Guard+Zeus](http://nepalonrails.com/blog/2013/10/setting-rails-engine-with-rspec-guard-and-zeus)
- [Creating an Engine with Guard, Zeus & RSpec](http://www.sentia.com.au/blog/rails-engines-rspec-zeus-and-guard)


### Synopsis

Guard allows local "continuous integration", checking for file changes and re-running related specs. It is similar but extremely more powerful when compared to Autotest.

Zeus is a Rails pre-loader, needed for quick re-runs of any test suite or rake task.


### Quick install & usage

Zeus must be installed locally (not inside the Gemfile or the gem specs):

`$ gem install zeus`

Open a console and start zeus with:

`$ zeus start`

Zeus will keep running in the console as long as the console is kept alive or CTRL-C is pressed.

Every sub-project has a 'runguard' script file to launch guard. After Zeus has been started, open other console and simply type:

`$ ./runguard`

Guard will remain active and watching for all the files enlisted by the configuration inside the Guardfile.

All sub-projects have already been configured with a custom Guardfile that defines which directories and files are to be watched for modifications. Rarely the Guardfile needs to be edited.

Hitting ENTER on the Guard console will re-launch all the test suite.
To display a list of commands, type `help` on the Guard prompt. Type `reset` to reset current Guard status. Type `exit` to quit Guard.


#### Current Guardfiles

- [Core engine Guardfile](https://github.com/steveoro/goggles_core/blob/master/Guardfile)
- [Main Client Guardfile](https://github.com/steveoro/goggles/blob/master/Guardfile)
- [Admin Client Guardfile](https://github.com/steveoro/goggles_admin/blob/master/Guardfile)

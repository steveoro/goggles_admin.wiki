# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 7: Passenger install & config.


### References:

- [Installing Passenger + Apache](https://www.phusionpassenger.com/library/install/apache/install/oss/trusty/)


### Install passenger:

Install Passenger w/ dedicated repo & the Apache2 module.
Install PGP key for the repo:

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
    $ sudo apt-get install -y apt-transport-https ca-certificates


Add APT repository:

    $ sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main > /etc/apt/sources.list.d/passenger.list'
    $ sudo apt-get update


Install Passenger + Apache modules:

    $ sudo apt-get install -y libapache2-mod-passenger
    $ sudo apt-get install apache2-threaded-dev


Eanble Passenger module & restart Apache: _(Not required most of the times)_

    $ sudo a2enmod passenger
    $ sudo apache2ctl restart


Check installation:

    $ sudo /usr/bin/passenger-config validate-install


Check Passenger memory stats with:

    $ sudo /usr/sbin/passenger-memory-stats


If you do not see any Apache processes or Passenger processes, then you probably have some kind of installation problem or configuration problem.



### Config passenger:

_[Remote]_

- [Passenger w/Apache: configuration](https://www.phusionpassenger.com/library/config/apache/reference/)
- [Passenger w/Apache: set correct Ruby value](https://www.phusionpassenger.com/library/config/apache/reference/#setting_correct_passenger_ruby_value)

Make sure current gemset is properly selected: `rvm list gemsets`
If not, select the correct one with `rvm use ruby-2.3.1@goggles-3.00 --default`

    $ which passenger-config
    /usr/bin/passenger-config
    
    $ /usr/bin/passenger-config --ruby-command

(typically: "`PassengerRuby /usr/local/rvm/gems/ruby-2.3.1@goggles-3.00/wrappers/ruby`")
Edit /etc/apache2/mods-available/passenger.conf and copy the output for Apache2, removing the existing "PassengerDefaultRuby":

    $ vi /etc/apache2/mods-available/passenger.conf

-----8<------

    [...]
    PassengerRuby /usr/local/rvm/gems/ruby-2.3.1@goggles-3.00/wrappers/ruby
    [...]

-----8<------


# HOWTO: install & configure RVM

#### References:

- [RVM install](http://rvm.io/rvm/install)


#### Install + setup

1. Follow the [installation steps](http://rvm.io/rvm/install) to add the PGP key to the local list (on a fresh install) and install RVM with autolibs:
    `\curl -sSL https://get.rvm.io | bash -s -- --autolibs=read-fail`

2. Make sure that RVM [is loaded as a function in you current shell](http://rvm.io/rvm/install#2-load-rvm-into-your-shell-sessions-as-a-function):
```
    $ type rvm -- | head -n 1
    rvm is a function
```

3. Test the installation by [reloading the shell configuration](http://rvm.io/rvm/install#3-reload-shell-configuration-amp-test)

4. Install the Ruby version required by most of the projects with:
  `$ rvm install ruby-2.3.1`

5. Switch to the correct Ruby version with:
  `$ rvm use 2.3.1`

6. [Troubleshooting](http://rvm.io/rvm/install#troubleshooting-your-install) your installation



#### Sample commands

- Set which Ruby will be using when creating gemsets:

  `$ rvm use 2.3.1`


- Create a new gemset using the current Ruby version:

  `$ rvm gemset create goggles-3.00`


- List existing gemsets:

  `$ rvm list gemsets`


- Use a specific gemset:

  `$ rvm use ruby-2.3.1@goggles-3.00`

# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 6: RVM install & config.


### References:

Follow the installation guidelines:

- [RVM: install](http://rvm.io/rvm/install)
- [RVM: troubleshooting multi-user install](http://rvm.io/support/troubleshooting#sudo)



### Install RVM + Ruby & gemset(s):

Add GPG signature and download RVM install script (with multi-user install):

    $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    $ sudo apt-get install curl
    $ sudo \curl -sSL https://get.rvm.io | sudo bash -s stable


Add root to the RVM group:

    $ usermod -a -G rvm root
    $ id root
    uid=0(root) gid=0(root) groups=0(root),1000(rvm)


Exit & login again. Test RVM installation with:

    $ type rvm | head -1

(It must be a function)


Add requirements:

    $ rvm requirements


Prepare & install Ruby & base gemsets:

```
    $ rvm install ruby-2.3.1
    $ rvm gemset create goggles-2.00
    $ rvm use ruby-2.3.1@goggles-2.00
    $ rvm gemset create goggles-3.00
    $ rvm use ruby-2.3.1@goggles-3.00 --default
    $ rvm list gemsets
```

To speed-up bundle creation, clone on a temp dir the project using git, then `cd` to the project dir to "wake-up" RVM and the automatic bundle creation (if the project has a `.versions.conf` file).

After building the project and verified that the bundle is complete, the whole directory for the project can be removed (it will be re-deployed via Capistrano):

```
    $ mkdir temp
    $ cd temp
    $ git clone https://github.com/steveoro/goggles.git
    $ gem update bundler
    $ cd goggles
    $ bundle check
    $ cd ..
    $ rm -R goggles
```

Done! The project gemset (`goggles`) is ready.

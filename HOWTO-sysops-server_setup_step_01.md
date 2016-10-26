# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 1: "essentials".

Login on remote server as root and execute the following:


### Update system packages:
_[Remote]_

    $ apt-get update
    $ apt-get upgrade



### Reconfigure time zone (to Amsterdam):
_[Remote]_

    $ dpkg-reconfigure tzdata



### Add Vim + others (if missing):
_[Remote]_

    $ apt-get install vim
    $ apt-get install bash-completion
    $ apt-get install bash-builtins
    $ apt-get install build-essential
    $ apt-get install git



### Setup Firewall (if missing):
_[Remote]_

    $ apt-get install ufw
    $ ufw allow ssh
    $ ufw allow http
    $ ufw allow https
    $ ufw allow postfix


(Port 443 is obviously required if the server has an HTTPS certificate)
Don't forget to open also the port to which MongoDB will be listening to for external connections:

    $ ufw allow 28017
    $ ufw enable
    $ ufw status verbose


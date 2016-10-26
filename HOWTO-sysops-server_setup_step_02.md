# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 2: SSH password-less access:

Password-less login is _required_ for full deployment automation.

- [How To Configure SSH Key-Based Authentication on a Linux Server](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)
- [Adding an SSH Key](http://antoniorus.com/add-ssh-key-to-an-existing-digitalocean-droplet/)

*The steps:*

1. Generate private/public key pair _locally_
2. Copy only the public key to _remote_
3. Configure SSH demon to remove password login to allow only key-based login

You should never save the file with contents starting with "BEGIN RSA PRIVATE KEY" on the server: this is your private key. Instead, put the public key into the ~/.ssh/authorized_keys file on the remote server.

This public key has the .pub extension when generated using ssh-keygen.

*Permissions (chmod):*

    - ~/.ssh (remote server) ................... 700
    - ~/.ssh/authorized_keys (remote server) ... 600
    - local private ............................ 600

The key pair can be generated with:

_[Local]_

    $ ssh-keygen -t rsa


In `/home/user/.ssh/authorized_keys` (on the remote server), add the public key (in Ubuntu, contents of `/home/user/.ssh/id_rsa.pub`) for the device the user will be logging in from.
This shall be repeated for all additional servers in which  need the user to log in to.

If the user has more than one device used to access the server, then it is advisable to have a public key for each device, with each public key on its own line in `/home/user/.ssh/authorized_keys`.


### Prepare the remote ssh config dir to receive the key:

_[Remote]_

    $ mkdir .ssh
    $ chmod 700 .ssh
    $ vi .ssh/authorized_keys

[ESC]+":wq" (Save & exit to have at least an empty file in config dir)

    $ chmod 600 .ssh/authorized_keys



### Generate locally a new ssh-key:

_[Local]_

    $ cd ~/.ssh
    $ ssh-keygen -t rsa

    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/steve/.ssh/id_rsa): goggles
    Enter passphrase (empty for no passphrase): WhateverYouThinkItIsAUsefulPassphraseYouTypeIt
    Enter same passphrase again: WhateverYouThinkItIsAUsefulPassphraseYouTypeIt
    The key fingerprint is:
    8a:2d:69:99:62:ff:70:65:e3:bd:42:15:e5:38:cc:8a [MD5] steve@wks-6.fasar
    The key's randomart image is: [...snip...]

(Obviously, this generated key's passphrase "`WhateverYouThinkItIsAUsefulPassphraseYouTypeIt`" is an example)

Add in current session memory the newly created identity to avoid re-entering the pass-phrase:
(This step should be repeated once for each new daily work session)

_[Local]_

    $ cd ~
    $ ssh-add .ssh/goggles

Copy the _public_ key to the remote server:

_[Local]_

    $ cat ~/.ssh/goggles.pub | ssh root@SERVER_IP_ADDRESS "cat >> ~/.ssh/authorized_keys"

...And password-less login will be possible. (As long as `ssh-add goggles` has been run locally)



### Configure ssh demon to allow only key-based login:

_[Remote]_

    $ vi /etc/ssh/sshd_config

Edit and set: *`PasswordAuthentication no`*.
Save & quit.
Restart SSH:

    $ service ssh restart


Test ssh password-less access with another console before logging out:

_[Local]_

    $ ssh root@SERVER_IP_ADDRESS

...Or: (when not using `ssh-add`)

    $ ssh -i /LOCAL_USER/.ssh/goggles root@SERVER_IP_ADDRESS

Logout from remote & enjoy. :-)


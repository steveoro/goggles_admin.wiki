# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 2.1: GitHub SSH key-based access.

In order to clone/pull from protected or private repos, a deploy key is needed.

_[Remote]_
1. Generate on the remote server a new ssh-key:

    $ cd ~/.ssh
    $ ssh-keygen -t rsa


2. Add this .pub key to your GitHub'ssh keys (assuming your user has at least read access grants to the repo)
2.1 Show the contents with a `cat ~/.ssh/id_rsa.pub`, copy the output and paste it into the Settings page of your GitHub account, under the "SSH keys" item.

3. Set the _private_ key as default ID in the server .shh/config file as below:

----8<-----_[vi ~/.ssh/config]_

    Host github.com
        HostName github.com
        User root
        IdentityFile ~/.ssh/id_rsa
----8<-----

4. Try to clone the repo on a remote server temp dir, using GitHub protocol for SSH cloning:

    `$ cd ~ ; mkdir temp ; cd temp`

    `$ git clone git@github.com:steveoro/goggles.git`


If everything succeeds, config is almost done. Make sure none of the below scenarios are about to happen.



### Things that can go wrong:

- A previously done half-broken deploy may have filled the bundle cache with wrong protocol URLs: clean the bundle cache, if possible.

- Make sure that all `Gemfile`s in the combined project that refer to private repos, are using the GitHub dedicated protocol URL for _SSH-based access_, that is: `git@github.com:<GITHUB_USERNAME>/<PROJECT_NAME>.git`



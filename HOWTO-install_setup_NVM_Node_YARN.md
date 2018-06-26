# HOWTO: Install & Setup NVM, Node (latest) & YARN package manager

NVM is a NodeJS version manager and allows for the latest version of NodeJS to be installed even when using an "already-dead-end" distro like OpenSuse 12 or 13. NVM works similarly to RVM and allows multiple versions of NodeJS to be installed on the same machine.

A recent/latest version (at least >= 8+) of NodeJS is required in order to use YARN.
YARN is the NodeJS package manager of choice for the `webpacker` gem, that is needed when using a **React** front-end in a **Rails 5.1** application.


### References:

- [NodeJS download page](https://nodejs.org/en/download/package-manager/#opensuse-and-sle)
- [NVM readme/install](https://github.com/creationix/nvm#install-script)
- [YARN stable](https://yarnpkg.com/en/docs/install#alternatives-stable)
- [How to use React with Webpacker and Rails 5.1](https://medium.com/react-on-rails/free-tutorial-how-to-use-react-with-webpacker-and-rails-5-1-92af8e8d9d63)


## Install NVM:

Get and install the latest version of NVM for the local user (as of this writing, 0.33.11):

```
  $> curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```


## Install NodeJS via NVM:

Use `nvm` to get the latest version of Node:

```
  $> nvm install node
```


## Install YARN:

Get and install the latest version of YARN for the local user:

```
  $> curl -o- -L https://yarnpkg.com/install.sh | bash
```


Simply follow the React tutorial above in order to install the required packages using `webpacker` install commands.
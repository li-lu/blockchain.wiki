# Prerequisite
[Install prerequisite](https://hyperledger.github.io/composer/installing/installing-prereqs.html#ubuntu) 

The following are prerequisites for installing the required development tools:

* Operating Systems: Ubuntu Linux 14.04 / 16.04 LTS (both 64-bit), or Mac OS 10.12
(_I use Ubuntu Linux 16.04 LTS_)
* Docker Engine: Version 17.03 or higher
* Docker-Compose: Version 1.8 or higher
* Node: 8.9 or higher (note version 9 is not supported)
* npm: v5.x
* git: 2.9.x or higher
* Python: 2.7.x
* A code editor of your choice, we recommend VSCode.

****Login as a normal user, rather than root.****
Do not su to root.
When installing prerequisites, use curl, then unzip using sudo.
Run prereqs-ubuntu.sh as a normal user. It may prompt for root password as some of it's actions are required to be run as root.
Do not use npm with sudo or su to root to use it.
Avoid installing node globally as root.**
* If you're running on Ubuntu, you can download the prerequisites using the following commands:

`curl -O https://hyperledger.github.io/composer/prereqs-ubuntu.sh`

`chmod u+x prereqs-ubuntu.sh`

* Next run the script - as this briefly uses sudo during its execution, you will be prompted for your password.

`./prereqs-ubuntu.sh`

[Installing the development environment](https://hyperledger.github.io/composer/installing/development-tools.html)
# Install Components
## Install the CLI tools
### Essential CLI tools
`npm install -g composer-cli`
### Utilities for running Rest Server
`npm install -g composer-rest-server`
### Utilities for generating application assets
`npm install -g generator-hyperledger-composer`
### Yeoman is a tool for generating applications
`npm install -g yo`
# Install Playground
$ npm install -g composer-playground

# Install Hyperledger Fabric
* `mkdir ~/fabric-tools && cd ~/fabric-tools`
* `curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.zip`
* `unzip fabric-dev-servers.zip`
* `cd ~/fabric-tools`
* `./downloadFabric.sh`
> Development only script for Hyperledger Fabric control
> Running 'createPeerAdminCard.sh'
> FABRIC_VERSION is unset, assuming hlfv1
> FABRIC_START_TIMEOUT is unset, assuming 15 (seconds)
> Using composer-cli at v0.16.4
> Successfully created business network card file to
>         Output file: /tmp/PeerAdmin@hlfv1.card
> Command succeeded


> Successfully imported business network card
>         Card file: /tmp/PeerAdmin@hlfv1.card
>         Card name: PeerAdmin@hlfv1

> Command succeeded
> Hyperledger Composer PeerAdmin card has been imported
> The following Business Network Cards are available:
> Connection Profile: hlfv1
> __________________________________________________
> | Card Name       | UserId    | Business Network |
> __________________________________________________
> | PeerAdmin@hlfv1 | PeerAdmin |                  |
> __________________________________________________
> Issue composer card list --name <Card Name> to get details a specific card
> Command succeeded

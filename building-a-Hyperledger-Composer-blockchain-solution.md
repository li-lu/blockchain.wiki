[Reference](https://hyperledger.github.io/composer/tutorials/developer-tutorial.html)
# Step One: Creating a Business Network Structure
1.   Create skeleton business network using Yeoman  
     >  `yo hyperledger-composer:businessnetwork`
1.   Enter `tutorial-network` for the network name, and desired information for description, author name, and author email.
1.   Select `Apache-2.0` as the license.
1.   Select `org.acme.biznet` as the namespace.

# Step Two: Define a Business Network
## Modelling assets, participants, and transactions
Modify org.acme.biznet.cto model file.
## Adding JavaScript transaction logic
Modify logic.js script file.
## Adding access control
Create a permissions.acl file in the tutorial-network directory.

# Step Three: Generate a Business Network Archive
1. Using the command line, navigate to the tutorial-network directory.
   > > `composer archive create -t dir -n .`
1. From the tutorial-network directory, run the following command:
After the command has run, a business network archive file called tutorial-network@0.0.1.bna has been created in the tutorial-network directory.

# Step Four: Deploying the Business Network

# Step Five: Generating a Rest Server

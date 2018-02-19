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
   > `composer archive create -t dir -n .`
1. From the tutorial-network directory, run the following command:
After the command has run, a business network archive file called tutorial-network@0.0.1.bna has been created in the tutorial-network directory.

# Step Four: Deploying the Business Network
After creating the .bna file, the business network can be deployed to the instance of Hyperledger Fabric. 
After the runtime has been installed, a business network can be deployed to the peer. For best practice, a new identity should be created to administrate the business network after deployment. This identity is referred to as a network admin.
## Retrieving the correct credentials
A PeerAdmin business network card with the correct credentials is already created as part of development environment installation.
## Deploying the business network
Deploying a business network to the Hyperledger Fabric requires the Hyperledger Composer chaincode to be installed on the peer, then the business network archive (.bna) must be sent to the peer, and a new participant, identity, and associated card must be created to be the network administrator. Finally, the network administrator business network card must be imported for use, and the network can then be pinged to check it is responding.
### To install the composer runtime, run the following command:
   > `composer runtime install --card PeerAdmin@hlfv1 --businessNetworkName tutorial-network`
### To deploy the business network
from the tutorial-network directory, run the following command:
   > `composer network start --card PeerAdmin@hlfv1 --networkAdmin admin --networkAdminEnrollSecret adminpw --archiveFile tutorial-network@0.0.1.bna --file networkadmin.card`
### To import the network administrator identity as a usable business network card
Run the following command:
 > `composer card import --file networkadmin.card`
### To check that the business network has been deployed successfully
run the following command to ping the network:
 > `composer network ping --card admin@tutorial-network`

# Step Five: Generating a Rest Server
1. To create the REST API, navigate to the tutorial-network directory and run the following command:  
    > `composer-rest-server`
1. Enter admin@tutorial-network as the card name.
1. Select never use namespaces when asked whether to use namespaces in the generated API.
1. Select No when asked whether to secure the generated API.
1. Select Yes when asked whether to enable event publication.
1. Select No when asked whether to enable TLS security.

The generated API is connected to the deployed blockchain and business network.


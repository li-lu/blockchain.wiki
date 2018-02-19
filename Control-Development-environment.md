# Starting Hyperledger Fabric
[Reference](https://hyperledger.github.io/composer/installing/development-tools.html)

The first time you start up a new runtime, you'll need to run the start script, then generate a PeerAdmin card:
> `cd ~/fabric-tools`

> `./startFabric.sh`

> `./createPeerAdminCard.sh`

# Stopping Hyperledger Fabric
You can stop and restart Hyperledge Fabric with following commands
> `~/fabric-tools/stopFabric.sh`, and start it again with ``~/fabric-tools/startFabric.sh``.

At the end of your development session, you run `~/fabric-tools/stopFabric.sh` and then `~/fabric-tools/teardownFabric.sh`. Note that if you've run the teardown script, the next time you start the runtime, you'll need to create a new PeerAdmin card just like you did on first time startup.

# Start the web app ("Playground")
> `composer-playground`

It will typically open your browser automatically, at the following address: http://localhost:8080/login
You should see the PeerAdmin@hlfv1 Card you created with the createPeerAdminCard script on your "My Business Networks" screen in the web app: if you don't see this, you may not have correctly started up your runtime!

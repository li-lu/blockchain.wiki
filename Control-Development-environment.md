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
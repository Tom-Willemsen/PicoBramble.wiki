# Building

Building is performed using [Maven](https://maven.apache.org/). 

## Dependencies
- The [FST serialization library](https://github.com/RuedigerMoeller/fast-serialization) is used to speed up serialization and deserialization of objects being sent across the network. 
- [jetty](https://eclipse.org/jetty/) is used to serve the web API and interface.

## Exporting as a runnable `.jar`
The easiest way to run a PicoBramble cluster is to export two runnable `.jar` archives:
- `mnode.jar` starts the master node and slave node. 
- `node.jar` starts a slave node.
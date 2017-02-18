# Building

Building is performed using [Maven](https://maven.apache.org/). 

## Dependencies
- The [FST serialization library](https://github.com/RuedigerMoeller/fast-serialization) is used to speed up serialization and deserialization of objects being sent across the network. 
- [jetty](https://eclipse.org/jetty/) is used to serve the web API and interface.
- [junit](http://junit.org/junit4/) is used to run the unit tests.
- [mockito](http://site.mockito.org/) is used to run the unit tests.
- [Log4j](https://logging.apache.org/log4j/2.x/) is used for logging.

## Exporting as a runnable `.jar`
The easiest way to run a PicoBramble cluster is to export two runnable `.jar` archives:
- `mnode.jar` starts the a manager node.
- `node.jar` starts a slave node.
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
- `mnode.jar` starts the a manager node. This should call a method which does:

```
Manager manager = new Manager(new MasterNodeRunner(), new ControllerNodeRunner());
manager.launchAll();
```

Where `MasterNodeRunner` and `ControllerNodeRunner` are user defined classes that implement the `IMasterNodeRunner` and `IControllerNodeRunner` interfaces, respectively.

- `node.jar` starts a slave node. This should call a method which does:

```
SlaveNode slaveNode = new SlaveNode("111.111.111.111", new SlaveNodeRunner());
slaveNode.run();
```

Where `SlaveNodeRunner` implements the `ISlaveNodeRunner` interface, and `111.111.111.111` is replaced by the IP address of *THIS* node in string form. This can be passed in as a command line argument, read from a configuration file, or obtained by any other relevant method.


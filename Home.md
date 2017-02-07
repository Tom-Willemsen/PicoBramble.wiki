# Introduction

PicoBramble is a library for running Jobs across multiple machines. It is designed specifically for a cluster of raspberry PIs; most of the functionality should work on any platform, but the diagnostic information (temperature, CPU speed) is very platform specific.

## Setup
The core project consists of two main components, performing three primary functions:

### Controller & master node
The controller node is responsible for defining a problem in such a way that it can be distributed across a number of computers.

The master node is responsible for collating the data that comes back from each job. A simple master node might simply log all incoming data to file(s), whereas a more complicated master node might have some logic to stitch together results from multiple jobs.

The controller and master nodes run together on the same computer.

### Slave node
This component runs on each computer that can be used to run jobs. It accepts data from the controller node, performs the job, and sends the result back to the master node.

# Building

Building is performed using [Maven](https://maven.apache.org/). 

## Dependencies
- The [FST serialization library](https://github.com/RuedigerMoeller/fast-serialization) is used to speed up serialization and deserialization of objects being sent across the network. 
- [jetty](https://eclipse.org/jetty/) is used to serve the web API.

## Exporting as a runnable `.jar`
The easiest way to run a PicoBramble cluster is to export two runnable `.jar` archives:
- `mnode.jar` starts the master node and slave node. 
- `node.jar` starts a slave node.

# Setup

See [wiki/Setup](https://github.com/Tom-Willemsen/PicoBramble/wiki/Setup).

# Running

See [wiki/Running](https://github.com/Tom-Willemsen/PicoBramble/wiki/Running).
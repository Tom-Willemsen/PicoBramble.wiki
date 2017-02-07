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

## Configuration

The configuration of the cluster is defined in `PicoBramble\PicoBramble\src\bramble\configuration\BrambleConfiguration.java`. At the very least, in this file, you will need to change `MASTER_NODE_IP` to the IP address of your master node. Remember to re-export both `.jar` files after the configuration is modified.

## Raspberry pi diagnostics
To use the raspberry pi diagnostics, you will need to run the following commands in your raspberry pi's shell, for each raspberry pi that you intend to use as a slave node:

`sudo chmod 444 /sys/class/thermal/thermal_zone0/temp`

`sudo chmod 444 /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq`

These commands make the system files readable by Java, which will report the temperatures and cpu speeds back to the master node. Note that you can use a multi-ssh utility (e.g. [MobaXterm](http://mobaxterm.mobatek.net/)) to make typing the same commands into multiple machines less tedious.

# Running

See [wiki/Running](https://github.com/Tom-Willemsen/PicoBramble/wiki/Running).
# Setup

## Configuration

The configuration of the cluster is defined in `PicoBramble\PicoBramble\src\bramble\configuration\BrambleConfiguration.java`. At the very least, in this file, you will need to change `MASTER_NODE_IP` to the IP address of your master node. Remember to re-export both `.jar` files after the configuration is modified.

## Raspberry pi diagnostics
To use the raspberry pi diagnostics, you will need to run the following commands in your raspberry pi's shell, for each raspberry pi that you intend to use as a slave node:

`sudo chmod 444 /sys/class/thermal/thermal_zone0/temp`

`sudo chmod 444 /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq`

These commands make the system files readable by Java, which will report the temperatures and cpu speeds back to the master node. Note that you can use a multi-ssh utility (e.g. [MobaXterm](http://mobaxterm.mobatek.net/)) to make typing the same commands into multiple machines less tedious.
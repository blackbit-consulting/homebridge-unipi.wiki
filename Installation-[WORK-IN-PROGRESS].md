## Prerequisites
* A UniPi Neuron Device, with Ubuntu Linux and the Evok API installed.
* NodeJS 11
* HomeBridge
* Optionally, the AVAHI Daemon (on Linux)
* Optionally, PM2

## Installation Modes

### Off-device
It is possible to install HomeBridge on a different device than the UniPi, however, I would not recommend it. There are 2 issues with that installation:

* Other HomeBridge plugins might have different system requirements, and cause conflicts
* It will require you to open-up the Evok API on the UniPi to interfaces other than the localhost interface, which may well cause security issues if you're network is ever breached.

### On device - **recommended**
The recommended installation is to run the plugin - and therefore homebridge - on the UniPi device.
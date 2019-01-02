# Welcome
## About
This [homebridge] plugin allows you to expose a UniPi Neuron Series device as a **HomeKit accessory**, with support for most of the on-board features exposed by the Evok API.

The **intended usage** is to install both HomeBridge and the plugin **ON the UniPi device**. This allows you to keep the Evok [NGiNX](https://www.nginx.com) configuration files unaltered, and doesn't expose the unprotected Evok API to the network. It also is the most stable homebridge setup - a single platform with no potentially conflicting plugins.

You can however install the plugin on an external homebridge instance, and link to a remote Evok API. Just read the installation section ;-)

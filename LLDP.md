Introduction
------------------

LLDP or Link-Layer Discovery Protocol is an industry standard protocol designed to supplant proprietary Link-Layer protocols such as EDP or CDP. The goal of LLDP is to provide an inter-vendor compatible mechanism to deliver Link-Layer notifications to adjacent network devices.

Usage
---------

At first ensure that the `lldpd` service is not running, then force it to run in cisco compatible mode, CDP or Cisco Discovery Protocol:

```sh
systemctl stop lldpd

lldpd -c   #CDP enabled
```
then detect the neghbor switch information connected to your network card:

```sh
lldpcli update
lldpcli show neighbors
```
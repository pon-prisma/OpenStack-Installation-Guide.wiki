## Introduction

In this guide, the step-by-step installation of OpenStack Icehouse is illustrated.
The commands after a `#` must be executed as the `root` user, while the ones after a `$` can be executed with any user (including `root`).
Features like IP addresses or passwords are kept general, with environment variables used instead (for example, `$MYSQL_IP` is used to replace `10.10.10.7`).

## Testbed Infrastructure Deployment

Each Openstack installation will have the following nodes with the relative configuration:

* **vm01** - controller node & network node on which Keystone, Nova, Neutron and Glance services run 

* **vm02** - compute node 1 on which Nova-Compute and Swift services run
    - vdb 100G per ceph 
    - vdc 100G per cinder (lvm)
    - vdd 100G per Swift

* **vm03** - compute node 2 (Nova-Compute) necessary to implement the Cluster Storage
    - vdb 100G per ceph
    - vdc 100G per Swift

* **vm04** - node on which Ceilometer and Heat services run
    - vdb 500G per mongodb
    - vdc 100G per Swift

The architecture to be deployed is sketched in figure.

![prompt_install](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/screenshots/Testbed%20Architecture%20Overview.001.jpg?raw=true)

## The installation roadmap
The installation guide is organised as follows:
* **Pre-requirements:** 
    * Step 1: Network interfaces configuration
    * Step 2: Install Network Time Protocol (NTP) 
    * Step 3: Install the MySQL Python library
    * Step 4: Install Openstack Packages 
* **Basic services installation**:
    * _Controller (+Network) node_:
        * Step 5: Controller node setup and MySQL installation/configuration
        * Step 6: Install rabbitMQ
        * Step 7: Install Keystone service
        * Step 8: Install Glance service
        * Step 9: Install Nova service
        * Step 10: Install Neutron service
        * Step 11: Install Horizon service
    * _Compute node_:
        * Step 12: Install Compute components
        * Step 13: Install Networking components
* **Advanced services installation**:
    * Swift
    * Cinder
    * Ceilometer 
    * Heat

## Pre-requirements

### Step 1: Network interfaces configuration

Each host has three NIC, attached to the following networks:

1. PUBLIC network (in this guide 10.10.10.0/24)
2. PRIVATE network (in this guide 10.10.20.0/24)
3. second PUBLIC network (in this guide 10.10.30.0/24)

For the basic configuration only the first two interfaces need to be configured. The third is used for ["flat public network" configuration](https://github.com/infn-bari-school/public-network/wiki).

The first two NICs must be preliminarly configured statically, as shown in the [`interfaces-pre-bridges.sample`](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/interfaces-pre-bridges.sample) file included.

In Ubuntu 14.04 the configuration for each interface is in a separate file (`/etc/network/interfaces.d/ethX.cfg`, with `X` the number of the interface: `eth0.cfg`, `eth1.cfg` and so on). The sample files are in the repository ([`eth0.cfg-pre-bridges.sample`](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/eth0.cfg.pre-bridge.sample), [`eth1.cfg-pre-bridges.sample`](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/eth1.cfg.pre-bridges.sample) and [`eth2.cfg-pre-bridges.sample`](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/eth2.cfg.pre-bridges.sample)).

Restart the network interfaces on every node:
```
# ifdown eth0 && ifup eth0
```
(repeat for all the interfaces you have configured. **note that if you turn off the interface you are connected to, e.g. via ssh, you loose connectivity**)

### Step 2: Install Network Time Protocol (NTP) 
```
# apt-get install -y ntp
```
### Step 3: Install the MySQL Python library
On all nodes other than the controller node, install the MySQL Python library:
```
# apt-get install python-mysqldb
```
### Step 4: Install Openstack Packages on all nodes
1. Install the Ubuntu Cloud Archive for Icehouse (not needed for Ubuntu 14.04):

        # apt-get install python-software-properties
        # add-apt-repository cloud-archive:icehouse

2. Update the package database and upgrade your system:

        # apt-get update
        # apt-get dist-upgrade

3. If you intend to use OpenStack Networking with Ubuntu 12.04, you should install a backported Linux kernel to improve the stability of your system. _This installation is not needed if you intend to use the legacy networking service_.

    Install the Ubuntu 13.10 backported kernel (not needed for Ubuntu 14.04):

        # apt-get install linux-image-generic-lts-saucy linux-headers-generic-lts-saucy

3. Reboot the system for all changes to take effect:

        # reboot

### Step 5: Modify the `/etc/hosts` file

Modify the `/etc/hosts` file on all nodes, as done in the sample file [hosts.sample](https://github.com/infn-bari-school/OpenStack-Icehouse-Installation/blob/master/hosts.sample)
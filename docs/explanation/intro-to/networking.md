---
myst:
  html_meta:
    description: Introduction to networking fundamentals on Ubuntu Server including TCP/IP, DNS, DHCP, routing, and network configuration basics.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(introduction-to-networking)=
# Introduction to networking

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/networking/intro-to-networking).
:::

Networks consist of two or more devices which are connected by either physical cabling or wireless links for the purpose of sharing information. Devices can be computer systems, printers, and related equipment.

In this overview, we'll take a look at some of the key principles involved in networks, and some of the most popular tools available to help you manage your networks.

## Networking key concepts

If you're new to networking, our explanatory {ref}`Networking key concepts <networking-key-concepts>` section provides an overview of some important concepts. It includes detailed discussion of the popular network protocols: TCP/IP; IP routing; TCP and UDP; and ICMP.

## Network configuration with Netplan

Ubuntu uses [Netplan](https://netplan.io/) to configure networks. Netplan is a high-level, distribution-agnostic tool that uses a [YAML configuration file](https://netplan.readthedocs.io/en/stable/netplan-yaml/) to define your network setup. Read {ref}`more about Netplan <about-netplan>`. 

If you are a server administrator, check out our explanatory guide on {ref}`configuring networks" <configuring-networks>`.

## Network tools and services

### DHCP

The Dynamic Host Configuration Protocol (DHCP) enables host computers to be automatically assigned settings from a server. To learn more about DHCP and how configuration works, we have {ref}`an explanatory guide <about-dhcp>`.

The recommended DHCP server for Ubuntu is **`isc-kea`** (available from 23.04 onward). There are also other DHCP servers available, including `dnsmasq` which provides combined DHCP and DNS functionality.

Learn how to {ref}`install isc-kea <install-isc-kea>` or explore other {ref}`DHCP server options <about-dhcp>`.

### Time synchronization

Network Time Protocol (NTP) synchronizes time between all devices on a network to within a few milliseconds of Coordinated Universal Time (UTC). Learn more about {ref}`time synchronization <about-time-synchronisation>`.

Time is primarily synchronized in Ubuntu by `chrony`. To find out how to configure this service, including Network Time Security (NTS) {ref}`read our how-to guide <chrony-client>`.

If you want to set up a server to *provide* NTP information, we suggest `chrony`. Learn {ref}`how to serve NTP using chrony <serve-ntp-with-chrony>` with this guide.

### The DPDK library

The [Data Plane Development Kit (DPDK)](https://www.dpdk.org/) is a set of libraries that improve network performance. Learn more {ref}`about DPDK and its use in Ubuntu <about-dpdk>`.

One popular piece of software that uses DPDK is Open vSwitch (OVS). It functions as a virtual switch in virtual machine (VM) environments, providing connectivity between VMs. OVS can run inside a VM or at the hypervisor level. Check out our guide to find out {ref}`how to use DPDK with Open vSwitch <dpdk-with-open-vswitch>`.

## Other networking functionality

### Samba

  If you need to network Ubuntu and Microsoft devices together, use Samba. To get started, check out our {ref}`introduction to Samba <introduction-to-samba>`.

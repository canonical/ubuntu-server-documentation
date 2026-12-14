---
myst:
  html_meta:
    description: Understanding networking in Ubuntu Server including key concepts, DHCP, DNS, Netplan, time synchronization, and DPDK configuration.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(explanation-networking)=
# Networking

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/networking/).
:::

This section contains introductions to (and more details about) various aspects of networking in Ubuntu. 

## Introduction

If you are new to networking, you should start with these pages to obtain an understanding of the key terms and concepts.

```{toctree}
:titlesonly:

intro-to/networking
Networking key concepts <networking/networking-key-concepts>
```

## Configuration

Network configuration in Ubuntu is managed using Netplan. Find out more {ref}`About Netplan <about-netplan>` or get started with our {ref}`network configuration <configuring-networks>` walk-through, which gives a practical demonstration.

```{toctree}
:hidden:

About Netplan <networking/about-netplan>
Configuring networks <networking/configuring-networks>
```

## Network tools

In our how-to section, we show how to set up virtual switching using Open vSwitch (OVS) and the Data Plane Development Kit (DPDK) library. This page discusses DPDK in more detail.

* {ref}`about-dpdk` discusses DPDK in more detail

```{toctree}
:hidden:

The DPDK library <networking/about-dpdk>
```

## DHCP

The Dynamic Host Configuration Protocol (DHCP) handles automatic IP address assignment.

* {ref}`About DHCP <about-dhcp>` gives details about DHCP and how it works

```{toctree}
:hidden:

About DHCP <networking/about-dhcp>
```

## Time synchronisation

* {ref}`About time synchronisation <about-time-synchronisation>` discusses the Network Time Protocol (NTP) and how it works

```{toctree}
:hidden:

Time synchronisation <networking/about-time-synchronisation>
```

## Network shares

Samba and Active Directory are two tools you will need if you want to share resources and directories between Linux and Windows systems.

* {ref}`introduction-to-samba` will talk you through the key concepts you will need to be able to follow our how-to guides on Samba
* Our {ref}`explanation-active-directory-integration` section has both an introduction and in-depth discussion about Active Directory integration

```{toctree}
:hidden:

intro-to/samba
active-directory
```

## See also

* How-to: {ref}`Networking section <how-to-networking>`

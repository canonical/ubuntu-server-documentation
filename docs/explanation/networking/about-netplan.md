---
myst:
  html_meta:
    description: "Learn about Netplan, Ubuntu's network configuration abstraction layer that simplifies network management with YAML files."
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(about-netplan)=
# About Netplan

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/networking/about-netplan).
:::

Network configuration on Ubuntu is handled through [Netplan](https://netplan.io/), which provides a high-level, distribution-agnostic way to define how the network on your system should be set up via a [YAML configuration file](https://netplan.readthedocs.io/en/stable/netplan-yaml/).

It is just as useful for configuring networking connectivity on a personal Raspberry Pi project as it is for enterprise systems administrators, who may need to configure and deploy complex networking setups in a consistent way across servers.

It is also flexible enough to be used in virtual environments and containerized deployments where network requirements might be more dynamic. Network bridges for VMs and containers can be straightforwardly defined in the YAML configuration file, and changed without needing to restart the entire network.

Netplan integrates with both of the primary Linux network management daemons: NetworkManager and systemd-networkd. For more general information about Netplan and how it works, see the [introduction to Netplan](https://netplan.readthedocs.io/en/stable/structure-id/) in the official Netplan documentation. 

Server admins may want to get started by checking out our guide to {ref}`configuring networks <configuring-networks>`.  For more specific networking tasks with Netplan, we recommend checking out the [list of how-to guides](https://netplan.readthedocs.io/en/stable/howto/) in their documentation.

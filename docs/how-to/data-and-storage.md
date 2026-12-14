---
myst:
  html_meta:
    description: Manage data and storage on Ubuntu Server with guides for OpenLDAP, databases, logical volumes, and backup solutions.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-data-and-storage)=
# Data and storage

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/storage/).
:::

The following sections provide details on various topics related to storing, managing and accessing data.

## Data management

* {ref}`how-to-openldap` shows how to set up and configure OpenLDAP
* {ref}`how-to-databases` provides details on two of the most common databases found in Ubuntu: MySQL and PostgreSQL

```{toctree}
:hidden:

openldap
databases
```

## Storage and backups

* {ref}`how-to-storage` shows how to set up and manage Logical Volumes
* {ref}`how-to-backups-and-version-control` presents common options for backing up your data and your system

```{toctree}
:hidden:

storage
backups
```

## See also

* Explanation: {ref}`explanation-data-and-storage`

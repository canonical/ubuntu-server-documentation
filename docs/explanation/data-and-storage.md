---
myst:
  html_meta:
    description: Understanding data management and storage in Ubuntu Server including OpenLDAP directory services, databases, and storage solutions.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(explanation-data-and-storage)=
# Data and storage

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/storage/).
:::

The following sections provide details on various topics related to storing, managing and accessing data.

## Data management

OpenLDAP is a popular implementation of the Lightweight Directory Access Protocol (LDAP), used for managing hierarchical data. It offers a way to store, organize and manage an organization's data such as employee accounts and computers. It facilitates centralised authentication and authorisation management.

```{toctree}
:titlesonly:

intro-to/openldap
```

Databases are also a common data management tool in any setup.

```{toctree}
:titlesonly:

intro-to/databases
```

## Storage

* Our {ref}`explanation-storage` section contains more detail about LVM and iSCSI
* Our {ref}`explanation-multipath` section explains the key concepts and common configuration setups for Device Mapper Multipathing

```{toctree}
:hidden:

storage
multipath
```

## See also

* How-to: {ref}`how-to-data-and-storage`
* Our {ref}`Backup section <how-to-backups-and-version-control>` discusses various backup strategies to protect your data

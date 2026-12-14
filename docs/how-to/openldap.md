---
myst:
  html_meta:
    description: Install and configure OpenLDAP on Ubuntu Server with guides for access control, replication, TLS, user management, and backup.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-openldap)=
# OpenLDAP

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/identity-management/openldap/).
:::

The Lightweight Directory Access Protocol, or LDAP, is a protocol for managing hierarchical data and accessing directories. The open source implementation used in Ubuntu is OpenLDAP.

These guides are intended to be sequential, so following them in the order presented below is suggested.

```{toctree}
:titlesonly:

Install OpenLDAP <openldap/install-openldap>
Set up access control <openldap/access-control>
OpenLDAP with replication <openldap/replication>
User and group management <openldap/users-and-groups>
OpenLDAP and TLS <openldap/ldap-and-tls>
Backup and restore <openldap/backup-and-restore>
Introduction to passthrough authentication <openldap/ldap-saslauthd-authentication-intro>
Passthrough authentication with Kerberos <openldap/ldap-saslauthd-kerberos>
Set up an LDAP client <openldap/ldap-client>
```

## See also

* How-to: {ref}`sssd-with-ldap`
* Explanation: {ref}`introduction-to-openldap`

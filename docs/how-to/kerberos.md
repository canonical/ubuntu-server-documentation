---
myst:
  html_meta:
    description: Install and configure Kerberos authentication on Ubuntu Server including KDC setup, service principals, and OpenLDAP backend integration.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-kerberos)=
# Kerberos

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/identity-management/kerberos/).
:::

This section assumes you have some familiarity with the terms and concepts used in Kerberos.

You will need a properly configured DNS server set up before you begin. See the {ref}`install-dns` page for instructions on how to set this up.

We recommend following this set of how-to guides in the order presented for best results.

```{toctree}
:titlesonly:

Install a Kerberos server <kerberos/install-a-kerberos-server>
Configure service principals <kerberos/configure-service-principals>
Kerberos encryption types <kerberos/kerberos-encryption-types>
Set up secondary KDC <kerberos/set-up-secondary-kdc>
Basic workstation authentication <kerberos/basic-workstation-authentication>
Kerberos with OpenLDAP backend <kerberos/kerberos-with-openldap-backend>
```
    
## See also

* Explanation: {ref}`introduction-to-kerberos`

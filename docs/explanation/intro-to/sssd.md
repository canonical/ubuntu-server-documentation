---
myst:
  html_meta:
    description: Introduction to SSSD (System Security Services Daemon) for centralized authentication and identity management from network sources.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(introduction-to-network-user-authentication-with-sssd)=
# Introduction to network user authentication with SSSD

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/identity-management/intro-to-sssd).
:::

The [System Security Services Daemon (SSSD)](https://sssd.io/) is a collection of daemons that handle authentication, authorisation, and user and group information from a variety of network sources. It's a useful tool for administrators of Linux and UNIX-based systems, particularly if enterprise systems need to integrate with other directory, access control and authentication services. 

## Common deployment scenarios

The SSSD supports a variety of authorization and identity services, such as Active Directory, LDAP, and Kerberos. The following guides will help you set up SSSD for:

- {ref}`Active Directory <sssd-with-active-directory>`
- {ref}`LDAP <sssd-with-ldap>`
- {ref}`LDAP and Kerberos <sssd-with-ldap-and-kerberos>`

## Integration with PAM and NSS

If you need to integrate remote sources into your system, SSSD's Pluggable Authentication Modules (PAM) and Name Service Switch (NSS) modules allow you to recognize remote users as valid users and identify them as members in user groups. In the event of network failure or other related problems, SSSD also can also cache this information, so that users can continue to login to the system.

## Troubleshooting

Canonical's {ref}`SSSD troubleshooting guide <troubleshooting-sssd>` can provide you with information on managing problems with SSSD.

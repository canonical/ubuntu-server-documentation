---
myst:
  html_meta:
    description: Ubuntu Server security guides for user management, firewalls, AppArmor, Kerberos, SSSD, OpenSSH, smart cards, and VPN configuration.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-security)=
# Security

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/security/).
:::

While a fresh Ubuntu installation is usually safe for immediate use, there are some additional steps you can take to introduce a layered approach to your system's security. If you are new to Ubuntu, you may want to refer to our {ref}`Introduction to security <introduction-to-security>` first for a general overview.

## General configuration

* {ref}`Users and groups management <user-management>` for setting up user accounts, permissions and password policies
* {ref}`Firewalls <firewalls>` are recommended for network security
* {ref}`AppArmor <apparmor>` limits permissions and access for the software running on your system
* {ref}`Console security <console-security>` for an additional physical security barrier
* {ref}`TPM-backed LUKS decryption <tpm-backed-luks-decryption-with-clevis>` to automate decryption of disks
* {ref}`Auditing with auditd <auditd>` records security-relevant events such as account changes and AppArmor denials

```{toctree}
:hidden:

User management <security/user-management>
Firewalls <security/firewalls>
AppArmor <security/apparmor>
Console security <security/console-security>
TPM-backed LUKS decryption with Clevis <security/tpm-backed-luks-decryption-with-clevis>
Auditing with auditd <security/auditd>
```

## Authentication

These tools are particularly useful for more advanced or complex setups.

* {ref}`how-to-kerberos` is a network authentication protocol providing identity verification for distributed systems
* {ref}`how-to-network-user-authentication-with-sssd` handles authentication, user/group information and authorisation from disparate network sources
* {ref}`Smart card authentication <smart-card-authentication>` provides a physical authentication method

```{toctree}
:hidden:

kerberos
sssd
Smart cards <security/smart-card-authentication>
```

## Cryptography

The Secure Shell (SSH) cryptographic protocol that provides secure channels on an unsecured network. In Ubuntu, OpenSSH is the most commonly used implementation of SSH. It provides a suite of utilities for encrypting data transfers and can also be used for remote login and authentication.

* {ref}`Obtain TLS certificates <obtain-tls-certificates>` covers both Let's Encrypt (for internet-facing servers) and running your own Certificate Authority (CA) for internal networks

```{toctree}
:titlesonly:

OpenSSH <security/openssh-server>
Obtain TLS certificates <security/obtain-tls-certificates>
Install a root CA certificate <security/install-a-root-ca-certificate-in-the-trust-store>
```

## Virtual Private Network (VPN)

VPNs are commonly used to provide encrypted, secure access to a network. Two of the most popular choices in Ubuntu are OpenVPN and WireGuard VPN.
 
* {ref}`OpenVPN <install-openvpn>` is a well-established option that supports many platforms besides Linux
* {ref}`how-to-wireguard-vpn` is a modern and performant option that removes a lot of the complexity from configuring a VPN

```{toctree}
:hidden:

OpenVPN <security/install-openvpn>
wireguard-vpn
```

## See also

* Explanation: {ref}`Introduction to security <introduction-to-security>`
* Explanation: {ref}`Security topics <explanation-security>`
* Reference: {ref}`security-architecture`

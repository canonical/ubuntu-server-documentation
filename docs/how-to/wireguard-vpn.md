---
myst:
  html_meta:
    description: Set up WireGuard VPN on Ubuntu Server for peer-to-site and site-to-site connections with security tips and troubleshooting.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-wireguard-vpn)=
# WireGuard VPN

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/security/vpns/wireguard-vpn/).
:::

WireGuard is a straightforward, modern, cross-platform VPN implementation. It is usually used to either connect a single system to a remote site ("peer-to-site") or to connect two distinct networks over the internet ("site-to-site").

```{toctree}
:titlesonly:

Peer-to-site <wireguard-vpn/peer-to-site>
Site-to-site <wireguard-vpn/site-to-site>
```

WireGuard can also be set up to route all traffic through the VPN. 

```{toctree}
:titlesonly:

Default gateway <wireguard-vpn/vpn-as-the-default-gateway>
```

There are also some common tasks and tips that will help you adjust your configuration to your needs.

```{toctree}
:titlesonly:

Common tasks <wireguard-vpn/common-tasks>
Security tips <wireguard-vpn/security-tips>
Troubleshooting <wireguard-vpn/troubleshooting>
```

## See also

* Explanation: {ref}`introduction-to-wireguard-vpn`

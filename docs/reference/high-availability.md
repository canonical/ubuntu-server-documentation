---
myst:
  html_meta:
    description: "Reference documentation for high availability clustering and failover configurations on Ubuntu Server."
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(reference-high-availability)=
# High availability

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/high-availability/).
:::

In Ubuntu 23.04 (Lunar) and onward, `pcs` became the recommended and supported tool for managing Pacemaker clusters. The 23.04 release is the last release where `crmsh` is available.

To migrate from `crmsh` to `pcs`, refer to our reference table of {ref}`corresponding commands <migrate-from-crmsh-to-pcs>`.

```{toctree}
:hidden:

Migrate from crmsh to pcs <high-availability/migrate-from-crmsh-to-pcs>
```

## See also

* How-to: {ref}`Set up a distributed replicated block device (DRBD) <install-drbd>`
* Explanation: {ref}`explanation-high-availability`

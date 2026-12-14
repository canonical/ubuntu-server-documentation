---
myst:
  html_meta:
    description: Manage software on Ubuntu Server with guides for package management, APT, automatic updates, release upgrades, and troubleshooting.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-managing-software)=
# Managing software

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/software/).
:::

```{toctree}
:hidden:

Package management <software/package-management>
```

* {ref}`Package management <package-management>` shows you how to manage the software on your system using APT, `dpkg`, and other package managers

## Updates

```{toctree}
:hidden:

Automatic updates <software/automatic-updates>
Upgrade your release <software/upgrade-your-release>
Snapshot service <software/snapshot-service>
```

* {ref}`Automatic updates <automatic-updates>` shows you how to configure (or turn off) automatic updates
* {ref}`Upgrade your release <upgrade-your-release>` shows you how to upgrade from one Ubuntu release to the next one
* {ref}`Snapshot service <snapshot-service>` shows you how to use the Ubuntu Snapshot Service to update packages to time-specific archive states.
* [Enable Proposed](https://ubuntu.com/project/docs/SRU/reference/enable-proposed/) shows you how to enable the -proposed pocket in order to test new packages before they are released to -updates.

## Troubleshooting

* {ref}`Reporting bugs <report-a-bug>` shows you how to report a bug using the Apport utility

```{toctree}
:hidden:

Reporting bugs <software/report-a-bug>
```

## See also

* Explanation: {ref}`explanation-managing-software`

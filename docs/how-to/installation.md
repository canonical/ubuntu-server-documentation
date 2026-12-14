---
myst:
  html_meta:
    description: Ubuntu Server installation guides for automatic installs, netboot, and architecture-specific setups including amd64, arm64, ppc64el, and s390x.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-server-installation)=
# Server installation

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/installation/advanced-installation/).
:::

If you are new to Ubuntu, we recommend our {ref}`basic installation <basic-installation>` tutorial to get you started.

## Automatic install

The Ubuntu Installer has its own documentation for automatic (or "hands off") installations. These guides from the Ubuntu Installer documentation are available for automatic installations.

* [Introduction to Automated Server installer](https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html)
* [Autoinstall quickstart](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/autoinstall-quickstart.html)
* [Autoinstall quickstart on s390x](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/autoinstall-quickstart-s390x.html)

## Advanced install

This list of guides contains installation instructions for architecture-specific and more advanced setups. Select your preferred architecture to see which guides are available.

`````{tab-set}

````{tab-item} **amd64**

* {ref}`Netboot install <how-to-netboot-the-server-installer-on-amd64>`

````

````{tab-item} **arm64**

* {ref}`Netboot install <netboot-the-server-installer-via-uefi-pxe-on-arm-aarch64-arm64-and-x86-64-amd64>`
* {ref}`Choose between the arm64 and arm64+largemem installer options <choosing-between-the-arm64-and-arm64-largemem-installer-options>`

````

````{tab-item} **ppc64el**

* {ref}`Netboot install <netboot-the-live-server-installer-on-ibm-power-ppc64el-with-petitboot>`
* {ref}`Virtual CD-ROM and Petitboot install <how-to-start-a-live-server-installation-on-ibm-power-ppc64el-with-a-virtual-cd-rom-and-petitboot>`

````

````{tab-item} **s390x**

* {ref}`Install via z/VM <interactive-live-server-installation-on-ibm-z-vm-s390x>`
* {ref}`Non-interactive IBM z/VM autoinstall <non-interactive-ibm-z-vm-autoinstall-s390x>`
* {ref}`Install via LPAR <interactive-live-server-installation-on-ibm-z-lpar-s390x>`
* {ref}`Non-interactive IBM Z LPAR autoinstall <non-interactive-ibm-z-lpar-autoinstall-s390x>`

````

`````

## See also

* Reference: {ref}`System requirements <system-requirements>`

```{toctree}
:hidden:

amd64 netboot install <installation/how-to-netboot-the-server-installer-on-amd64>
arm64 netboot install <installation/netboot-the-server-installer-via-uefi-pxe-on-arm-aarch64-arm64-and-x86-64-amd64>
Choose between the arm64 and arm64+largemem installer options <installation/choosing-between-the-arm64-and-arm64-largemem-installer-options>
ppc64el netboot install <installation/netboot-the-live-server-installer-on-ibm-power-ppc64el-with-petitboot>
Virtual CD-ROM and Petitboot install on ppc64el <installation/how-to-start-a-live-server-installation-on-ibm-power-ppc64el-with-a-virtual-cd-rom-and-petitboot>
s390x install via z/VM <installation/interactive-live-server-installation-on-ibm-z-vm-s390x>
Non-interactive IBM z/VM autoinstall (s390x) <installation/non-interactive-ibm-z-vm-autoinstall-s390x>
s390x install via LPAR <installation/interactive-live-server-installation-on-ibm-z-lpar-s390x>
Non-interactive IBM Z LPAR autoinstall (s390x) <installation/non-interactive-ibm-z-lpar-autoinstall-s390x>
```

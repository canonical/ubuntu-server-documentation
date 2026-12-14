---
myst:
  html_meta:
    description: Create and manage virtual machines on Ubuntu Server using Multipass, UVtool, QEMU, libvirt, and virt-manager with these comprehensive guides.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-virtualisation)=
# Virtualisation

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/virtualization/).
:::

In this section we show how to install, configure and use various options for creating virtual machines (VMs). For more information about these options, you may want to refer to our {ref}`Introduction to virtualization <introduction-to-virtualization>`
  
## Virtual machines

```{toctree}
:hidden:

LXD <virtualisation/lxd>
Multipass <virtualisation/multipass>
UVtool <virtualisation/cloud-image-vms-with-uvtool>
QEMU <virtualisation/qemu>
AMD SEV <virtualisation/sev-snp>
Intel TDX <virtualisation/intel-tdx>
Hardware enablement virtualization stack <virtualisation/virt-hwe>
```

* {ref}`LXD containers and virtual machines <lxd>`
* {ref}`Create VMs with Multipass <create-vms-with-multipass>`
* {ref}`Create cloud image VMs with UVtool <cloud-image-vms-with-uvtool>`
* {ref}`QEMU <qemu>`
* {ref}`Confidential Computing with AMD <sev-snp>`
* {ref}`Confidential Computing with Intel <intel-tdx>`
* {ref}`Hardware Enablement Virtualization Stack <virt-hwe>`

## VM tooling

```{toctree}
:hidden:

Libvirt and virsh <virtualisation/libvirt>
virt-manager <virtualisation/virtual-machine-manager>
Nested virtualization <virtualisation/enable-nested-virtualisation>
```

* {ref}`How to use the libvirt library with virsh <libvirt>`
* {ref}`How to use virt-manager and other virt* tools <virtual-machine-manager>`
* {ref}`How to enable nested virtualisation <enable-nested-virtualisation>`

## Ubuntu in other virtual environments

```{toctree}
:hidden:

Ubuntu on Hyper-V <virtualisation/ubuntu-on-hyper-v>
```

* {ref}`Setting up Ubuntu on Hyper-V <ubuntu-on-hyper-v>` (Windows 11)

## See also

* Explanation: {ref}`explanation-virtualisation`

---
myst:
  html_meta:
    description: Choose between Ubuntu Server arm64 (4k page size) and arm64+largemem (64k page size) installer options based on your workload requirements.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(choosing-between-the-arm64-and-arm64-largemem-installer-options)=
# Choose between the arm64 and arm64+largemem installer options

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/installation/advanced-installation/choosing-between-the-arm64-and-arm64-largemem-installer-options).
:::

From 22.04.4 onward, Ubuntu will provide both 4k and 64k page size kernel ISOs for ARM servers.

The default **arm64** ISO will still use a 4k page size kernel, while the new 64k page size kernel ISO is named **arm64+largemem**.

* [arm64 4k ISO download](https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.5-live-server-arm64.iso)
* [arm64+largemem ISO download](https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.5-live-server-arm64+largemem.iso)

## The default arm64 (4k) option

The 4k page size is the default in our arm64 ISO. It is suitable for workloads with many small processes, or environments with tight memory constraints. Typical use cases include (but are not limited to):

* Web servers
* Embedded devices
* General purpose/build systems

## The arm64+largemem (64k) option

Our new **arm64+largemem** ISO includes a kernel with 64k page size. A larger page size can increase throughput, but comes at the cost of increased memory use, making this option more suitable for servers with plenty of memory. Typical use cases for this ISO include:

* Machine learning
* Databases with many large entries
* {term}`High performance computing <HPC>`
* etc.

:::{note}
It is possible to switch between these kernel options after installation by installing the other kernel alternative, rebooting, and selecting the new kernel from the GRUB menu.
:::

## Switching kernels post-installation

To switch between the two kernels after the initial installation you can run the following commands, replacing `<desired-kernel>` with `linux-generic-64k` when swapping to 64k, or `linux-generic` when swapping to the default 4k kernel:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt update
```
```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install <desired-kernel>
```
```{terminal}
:copy:
:user:
:host:
:dir:
sudo reboot
```

Upon reboot you will be greeted with the GRUB menu (you may need to hold down the {kbd}`Shift` key during the reboot for it to appear). Select “Advanced Options for Ubuntu”, then select your desired kernel to boot into Ubuntu.

To permanently change the default to your `<desired-flavour>`, replace `<desired-flavour>` with `generic` or `generic-64k` and then run the following command:

```{terminal}
:copy:
:user:
:host:
:dir:
echo "GRUB_FLAVOUR_ORDER=<desired-flavour>" | sudo tee /etc/default/grub.d/local-order.cfg
```

To apply your change run:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo update-grub
```

Future boots will automatically use your new desired kernel flavour. You can verify this by rebooting using:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo reboot
```

And then running the following command to display the active kernel: 

```{terminal}
:copy:
:user:
:host:
:dir:
uname -r
```

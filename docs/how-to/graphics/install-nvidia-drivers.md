---
myst:
  html_meta:
    description: Install NVIDIA drivers on Ubuntu Server using ubuntu-drivers tool for UDA desktop drivers or ERD server drivers with Fabric Manager.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(nvidia-drivers-installation)=
# NVIDIA drivers installation

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/graphical-interface/gpu-drivers/install-nvidia-drivers).
:::

This page shows how to install the NVIDIA drivers from the command line, using either the `ubuntu-drivers` tool (recommended), or APT.

:::{warning}
NVIDIA drivers installed from sources outside of those listed in this guide could potentially overwrite those provided by `ubuntu-drivers` and may break secure boot.
:::

## NVIDIA drivers releases

We package two types of NVIDIA drivers:

1. **Unified Driver Architecture (UDA)** drivers - which are recommended for the generic desktop use, and which you can also find [on the NVIDIA website](https://www.nvidia.com/en-us/drivers/unix/).

1. **Enterprise Ready Drivers** ({term}`ERD`) - which are recommended on servers and for computing tasks. Their packages can be recognized by the `-server` suffix. You can read more about these drivers [in the NVIDIA documentation](https://docs.nvidia.com/datacenter/tesla/index.html).

Additionally, we package the **NVIDIA Fabric Manager** and the **NVIDIA Switch Configuration and Query (NSCQ) Library**, which you will only need if you have NVswitch hardware. The Fabric Manager and NSCQ library are only available with the ERDs or `-server` driver versions.

## Check driver versions

To check the version of your currently running driver:

```{terminal}
:copy:
:user:
:host:
:dir:
cat /proc/driver/nvidia/version
```

## The recommended way (ubuntu-drivers tool)

The `ubuntu-drivers` tool relies on the same logic as the "Additional Drivers" graphical tool, and allows more flexibility on desktops and on servers.

The `ubuntu-drivers` tool is recommended if your computer uses Secure Boot, since it will, by default, only install the pre-built, signed drivers which are known to work with Secure Boot. (Refer to "Building your own kernel modules using the NVIDIA DKMS package" later in this page if you have a specific use case that requires the DKMS drivers.)

Note that if you currently have a version of the Nvidia drivers installed that conflicts with those being installed by `ubuntu-drivers`, `ubuntu-drivers` will uninstall your original drivers before installing the new drivers.

### Ensure your system and kernel is up-to-date

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt update && sudo apt upgrade
```

After the update is complete, reboot your system.

### Check the available drivers for your hardware

For desktop:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers list
```

or, for servers:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers list --gpgpu

nvidia-driver-470
nvidia-driver-470-server
nvidia-driver-535
nvidia-driver-535-open
nvidia-driver-535-server
nvidia-driver-535-server-open
nvidia-driver-550
nvidia-driver-550-open
nvidia-driver-550-server
nvidia-driver-550-server-open
```

### Installing the drivers for generic use (e.g. desktop and gaming)

You can either rely on automatic detection, which will install the driver that is considered the best match for your hardware:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers install
```

Or you can tell the `ubuntu-drivers` tool which driver you would like installed. If this is the case, you will have to use the driver version (such as `535`) that you saw when you used the `ubuntu-drivers list` command.

Let's assume we want to install the `535` driver:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers install nvidia:535
```

### Installing the drivers on servers and/or for computing purposes

You can either rely on automatic detection, which will install the driver that is considered the best match for your hardware:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers install --gpgpu
```

Or you can tell the `ubuntu-drivers` tool which driver you would like installed. If this is the case, you will have to use the driver version (such as `535`) and the `-server` suffix that you saw when you used the `ubuntu-drivers list --gpgpu` command.

Let's assume we want to install the `535-server` driver (listed as `nvidia-driver-535-server`):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers install --gpgpu nvidia:535-server
```

You will also want to install the following additional components:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nvidia-utils-535-server
```

#### Optional step

If your system comes with NVswitch hardware, then you will want to install Fabric Manager and the NVSwitch Configuration and Query library. You can do so by running the following:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nvidia-fabricmanager-535 libnvidia-nscq-535
```

:::{note}
While `nvidia-fabricmanager` and `libnvidia-nscq` do not have the same `-server` label in their name, they are really meant to match the `-server` drivers in the Ubuntu archive. For example, `nvidia-fabricmanager-535` will match the `nvidia-driver-535-server` package version (not the `nvidia-driver-535 package`).
:::

## Manual driver installation (using APT)

Installing the NVIDIA driver manually means installing the correct kernel modules first, then installing the metapackage for the driver series.

### Installing the kernel modules

If your system uses Secure Boot (as most x86 modern systems do), your kernel will require the kernel modules to be signed. There are two (mutually exclusive) ways to achieve this.

#### Installing the pre-compiled NVIDIA modules for your kernel

Install the metapackage for your kernel flavour (e.g. `generic`, `lowlatency`, etc) which is specific to the driver branch (e.g. `535`) that you want to install, and whether you want the compute vs. general display driver (e.g. `-server` or not):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install linux-modules-nvidia-${DRIVER_BRANCH}${SERVER}-${LINUX_FLAVOUR}
```

(e.g. `linux-modules-nvidia-535-generic`)

Check that the modules for your specific kernel/{term}`ABI` were installed by the metapackage:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt-cache policy linux-modules-nvidia-${DRIVER_BRANCH}${SERVER}-$(uname -r)
```

(e.g. `sudo apt-cache policy linux-modules-nvidia-535-$(uname -r)`)

If the modules were not installed for your current running kernel, upgrade to the latest kernel or install them by specifying the running kernel version:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install linux-modules-nvidia-${DRIVER_BRANCH}${SERVER}-$(uname -r)
```

(e.g. `sudo apt install linux-modules-nvidia-535-$(uname -r)`)

#### Building your own kernel modules using the NVIDIA DKMS package

Note: We don't recommend using the DKMS modules unless you are running a custom kernel for which the prebuilt drivers are not supported. This is because the DKMS drivers are not signed with Canonical's key and thus do not support secure boot.

Install the relevant NVIDIA {term}`DKMS` package and `linux-headers` to build the kernel modules, and enroll your own key to sign the modules.

Install the `linux-headers` metapackage for your kernel flavour (e.g. `generic`, `lowlatency`, etc):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install linux-headers-${LINUX_FLAVOUR}
```

Check that the headers for your specific kernel were installed by the metapackage:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt-cache policy linux-headers-$(uname -r)
```

If the headers for your current running kernel were not installed, install them by specifying the running kernel version:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install linux-headers-$(uname -r)
```

Finally, install the NVIDIA DKMS package for your desired driver series (this may automatically guide you through creating and enrolling a new key for Secure Boot):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nvidia-dkms-${DRIVER_BRANCH}${SERVER}
```

Alternatively, you can use ubuntu-drivers to automatically select an appropriate dkms driver branch:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ubuntu-drivers install --include-dkms
```

### Installing the user-space drivers and the driver libraries

After installing the correct kernel modules (see the relevant section of this document), install the correct driver metapackage:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nvidia-driver-${DRIVER_BRANCH}${SERVER}
```

#### (Optional) Installing Fabric Manager and the NSCQ library

If your system comes with NVswitch hardware, then you will want to install Fabric Manager and the NVSwitch Configuration and Query library. You can do so by running the following:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nvidia-fabricmanager-${DRIVER_BRANCH} libnvidia-nscq-${DRIVER_BRANCH}
```

:::{note}
While `nvidia-fabricmanager` and `libnvidia-nscq` do not have the same `-server` label in their name, they are really meant to match the `-server` drivers in the Ubuntu archive. For example, `nvidia-fabricmanager-535` will match the `nvidia-driver-535-server` package version (not the `nvidia-driver-535` package).
:::

## Switching between pre-compiled and DKMS modules

1. Uninstalling the NVIDIA drivers (below)

2. Manual driver installation using APT

### Uninstalling the NVIDIA drivers

Remove any NVIDIA packages from your system:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt --purge remove '*nvidia*${DRIVER_BRANCH}*'
```

If you are unsure which `${DRIVER_BRANCH}` to pick for removal you might look at the installed nvidia packages and see the different `${DRIVER_BRANCH}` numbers that are present on your system.
Since `autoremove` will take care of all indirect dependencies it is sufficient to list those that have been directly installed by using `apt-mark`.

```{terminal}
:copy:
:user:
:host:
:dir:
apt-mark showmanual | grep nvidia`.
```

Remove any additional packages that may have been installed as a dependency (e.g. the `i386` libraries on amd64 systems) and which were not caught by the previous command:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt autoremove
```

## Transitional packages to new driver branches

When NVIDIA stops support on a driver branch, then Canonical will transition you to the next supported driver branch automatically if you try to install that driver branch.

See NVIDIA's [current support matrix](https://docs.nvidia.com/datacenter/tesla/drivers/index.html) in their documentation.

## Troubleshooting

### Driver/library version mismatch error

If you encounter the following error when running the [nvidia-smi](https://developer.nvidia.com/system-management-interface) command:

```{terminal}
:output-only:
Failed to initialize NVML: Driver/library version mismatch
```

This typically indicates that the userspace driver packages were upgraded while the kernel module is still on the older version (for example, the client reports one driver version while the kernel module reports another). This situation often occurs after a system upgrade. To verify this, check the kernel logs:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo dmesg
```

Look for error messages similar to:

```{terminal}
:output-only:
NVRM: API mismatch: the client has the version 570.172.08, but
NVRM: this kernel module has the version 570.158.01.  Please
NVRM: make sure that this kernel module and all NVIDIA driver
NVRM: components have the same version.
```

**Solution**: Rebooting the system will load the updated kernel module and bring the versions back in sync.

### No devices were found error

If you encounter the following error when running the [nvidia-smi](https://developer.nvidia.com/system-management-interface) command:

```{terminal}
:output-only:
No devices were found
```

This may occur if the open-source NVIDIA kernel driver [`nouveau`](https://nouveau.freedesktop.org/) is pre-installed and loaded, which conflicts with the proprietary NVIDIA driver. To check whether `nouveau` is loaded:

```{terminal}
:copy:
:user:
:host:
:dir:
lsmod | grep nouveau
```

**Solution**: If `nouveau` kernel module is loaded, blocklist it and rebuild the `initramfs`:

```{terminal}
:copy:
:user:
:host:
:dir:
echo "blacklist nouveau" | sudo tee /etc/modprobe.d/disable-nouveau.conf
echo "options nouveau modeset=0" | sudo tee -a /etc/modprobe.d/disable-nouveau.conf
sudo rmmod nouveau || true
sudo update-initramfs -u
```

Then reboot the system for the changes to take effect.

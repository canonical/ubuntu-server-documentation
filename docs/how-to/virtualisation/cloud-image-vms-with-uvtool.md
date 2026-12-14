---
myst:
  html_meta:
    description: Create Ubuntu virtual machines quickly using uvtool to synchronize and deploy cloud images locally with libvirt on Ubuntu 14.04+.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(cloud-image-vms-with-uvtool)=
# Create cloud image VMs with UVtool

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/virtualization/virtual-machines/cloud-image-vms-with-uvtool).
:::

With Ubuntu being one of the most popular operating systems on many cloud platforms, the availability of stable and secure cloud images has become very important. Since Ubuntu 12.04 LTS, the use of cloud images outside of a cloud infrastructure has been improved so that it is now possible to use those images to create a virtual machine without needing a complete installation.

## Creating virtual machines using `uvtool`

Starting with Ubuntu 14.04 LTS, a tool called `uvtool` has greatly facilitated the creation of virtual machines (VMs) using cloud images. `uvtool` provides a simple mechanism for synchronizing cloud images locally and using them to create new VMs in minutes.

## Install `uvtool` packages

The following packages and their dependencies are required in order to use `uvtool`:

- `uvtool`

- `uvtool-libvirt`

To install `uvtool`, run:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt -y install uvtool uvtool-libvirt
```

This will install `uvtool`'s main commands, `uvt-simplestreams-libvirt` and `uvt-kvm`.

:::{note}
You might need to log out and log in again to use libvirt without root privilege.
If not, you might encounter a Permission denied error in the later steps.
:::

## Get the Ubuntu cloud image with `uvt-simplestreams-libvirt`

This is one of the major simplifications that `uvtool` provides. It knows where to find the cloud images so you only need one command to get a new cloud image. For instance, if you want to synchronize all cloud images for the amd64 architecture, the `uvtool` command would be:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-simplestreams-libvirt --verbose sync arch=amd64
```

After all the images have been downloaded from the Internet, you will have a complete set of locally-stored cloud images. To see what has been downloaded, use the following command:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-simplestreams-libvirt query

release=bionic arch=amd64 label=daily (20191107)
release=focal arch=amd64 label=daily (20191029)
...
```

In the case where you want to synchronize only one specific cloud image, you need to use the `release=` and `arch=` filters to identify which image needs to be synchronized.

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-simplestreams-libvirt sync release=DISTRO-SHORT-CODENAME arch=amd64
```

Furthermore, you can provide an alternative URL to fetch images from. A common case is the daily image, which helps you get the very latest images, or if you need access to the not-yet-released development release of Ubuntu. As an example:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-simplestreams-libvirt sync --source http://cloud-images.ubuntu.com/daily [... further options]
```

## Create a valid SSH key

To connect to the virtual machine once it has been created, you must first have a valid SSH key available for the Ubuntu user. If your environment does not have an SSH key, you can create one using the `ssh-keygen` command:

```{terminal}
:copy:
:user:
:host:
:dir:
ssh-keygen

Generating public/private rsa key pair.
Enter file in which to save the key (/home/ubuntu/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/ubuntu/.ssh/id_rsa.
Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub.
The key fingerprint is:
4d:ba:5d:57:c9:49:ef:b5:ab:71:14:56:6e:2b:ad:9b ubuntu@DISTRO-SHORT-CODENAMES
The key's randomart image is:
+--[ RSA 2048]----+
|               ..|
|              o.=|
|          .    **|
|         +    o+=|
|        S . ...=.|
|         o . .+ .|
|        . .  o o |
|              *  |
|             E   |
+-----------------+
```

## Create the VM using `uvt-kvm`

To create a new virtual machine using `uvtool`, run the following in a terminal:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm create firsttest
```

This will create a VM named `firsttest` using the current locally-available LTS cloud image. If you want to specify a release to be used to create the VM, you need to use the `release=` filter, and the short codename of the release, e.g. "jammy":

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm create secondtest release=DISTRO-SHORT-CODENAME
```

The `uvt-kvm wait` command can be used to wait until the creation of the VM has completed:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm wait secondttest
```

### Connect to the running VM

Once the virtual machine creation is completed, you can connect to it using SSH:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm ssh secondtest
```

You can also connect to your VM using a regular SSH session using the IP address of the VM. The address can be queried using the following command:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm ip secondtest

192.168.122.199
```
```{terminal}
:copy:
:user:
:host:
:dir:
ssh -i ~/.ssh/id_rsa ubuntu@192.168.122.199

[...]
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ubuntu@secondtest:~$ 
```

## Get the list of running VMs

You can get the list of VMs running on your system with the `uvt-kvm list` command.

## Destroy your VM

Once you are finished with your VM, you can destroy it with:

```{terminal}
:copy:
:user:
:host:
:dir:
uvt-kvm destroy secondtest
```

:::{note}
Unlike libvirt's `destroy` or `undefine` actions, this will (by default) also remove the associated virtual storage files.
:::

## More `uvt-kvm` options

The following options can be used to change some of the characteristics of the VM that you are creating:

- `--memory` : Amount of RAM in megabytes. Default: 512.

- `--disk` : Size of the OS disk in gigabytes. Default: 8.

- `--cpu` : Number of CPU cores. Default: 1.

Some other parameters will have an impact on the cloud-init configuration:

- `--password <password>` : Allows logging into the VM using the Ubuntu account and this provided password.

- `--run-script-once <script_file>` : Run `script_file` as root on the VM the first time it is booted, but never again.

- `--packages <package_list>` : Install the comma-separated packages specified in `package_list` on first boot.

A complete description of all available modifiers is available in the {manpage}`uvt-kvm(1)` manual pages.


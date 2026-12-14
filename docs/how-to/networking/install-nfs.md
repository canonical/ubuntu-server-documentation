---
myst:
  html_meta:
    description: Set up NFS on Ubuntu to share files over a network, including optional Kerberos authentication.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(install-nfs)=
# Network File System (NFS)

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/networking/sharing/install-nfs).
:::

NFS allows a system to share directories and files with others over a network. By using NFS, users and programs can access files on remote systems almost as if they were local files.

Some of the most notable benefits that NFS can provide are:

- Local workstations use less disk space because commonly used data can be stored on a single machine and still remain accessible to others over the network.

- There is no need for users to have separate home directories on every network machine. Home directories could be set up on the NFS server and made available throughout the network.

- Storage devices such as floppy disks, CDROM drives, and USB Thumb drives can be used by other machines on the network. This may reduce the number of removable media drives throughout the network.

:::{warning}
If you use **NFS and authd** at the same time, you must add a Kerberos configuration on both the client and the server. Otherwise, you will encounter permission issues due to mismatched user and group identifiers.

For details, see [Using authd with NFS](https://documentation.ubuntu.com/authd/stable-docs/howto/use-with-nfs/).
:::

## Installation

At a terminal prompt enter the following command to install the NFS Server:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nfs-kernel-server
```

To start the NFS server, you can run the following command at a terminal prompt:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl start nfs-kernel-server.service
```

## Configuration

You can configure the directories to be exported by adding them to the `/etc/exports` file. For example:

```text
/srv     *(ro,sync,subtree_check)
/home    *.hostname.com(rw,sync,no_subtree_check)
/scratch *(rw,async,no_subtree_check,no_root_squash)
```

Make sure any custom mount points you're adding have been created (`/srv` and `/home` will already exist):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo mkdir /scratch
```

Apply the new config via:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo exportfs -a
```

You can replace `*` with one of the {term}`hostname` formats. Make the hostname declaration as specific as possible so unwanted systems cannot access the NFS mount. Be aware that `*.hostname.com` will match `foo.hostname.com` and all its subdomains, as the `*` character also matches dots.

The *`sync`*/*`async`* options control whether changes are guaranteed to be committed to stable storage before replying to requests. *`async`* thus gives a performance benefit but risks data loss or corruption. Some older versions of `exportfs` will issue a warning if this option is left unspecified.

*`subtree_check`* and *`no_subtree_check`* enables or disables a security verification that subdirectories a client attempts to mount for an exported {term}`filesystem` are ones they're permitted to do so. This verification step has some performance implications for some use cases, such as home directories with frequent file renames. Read-only filesystems are more suitable to enable *`subtree_check`* on. In some older versions, `exportfs` will warn if this option is left unspecified.

There are a number of optional settings for NFS mounts for tuning performance, tightening security, or providing conveniences. These settings each have their own trade-offs so it is important to use them with care, only as needed for the particular use case. *`no_root_squash`*, for example, adds a convenience to allow root-owned files to be modified by any client system's root user; in a multi-user environment where executables are allowed on a shared mount point, this could lead to security problems.

Please see the {manpage}`exports(5)` manual page for details about this configuration file.

## NFS Client Configuration

To enable NFS support on a client system, enter the following command at the terminal prompt:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nfs-common
```

Use the mount command to mount a shared NFS directory from another machine, by typing a command line similar to the following at a terminal prompt:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo mkdir /opt/example
```
```{terminal}
:copy:
:user:
:host:
:dir:
sudo mount example.hostname.com:/srv /opt/example
```

:::{warning}
The mount point directory `/opt/example` must exist. There should be no files or subdirectories in the `/opt/example` directory, else they will become inaccessible until the nfs filesystem is unmounted.
:::

An alternate way to mount an NFS share from another machine is to add a line to the `/etc/fstab` file. The line must state the hostname of the NFS server, the directory on the server being exported, and the directory on the local machine where the NFS share is to be mounted.

The general syntax for the line in `/etc/fstab` file is as follows:

```text
example.hostname.com:/srv /opt/example nfs
```

:::{note}
Details about all the NFS related options that can go into `/etc/fstab` can be found in the {manpage}`nfs(5)` manual page.
:::

After modifying `/etc/fstab`, systemd should be told about the change, otherwise you will get this warning when trying to mount:

```text
mount: (hint) your fstab has been modified, but systemd still uses
       the old version; use 'systemctl daemon-reload' to reload.
```

Therefore, issue the command:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl daemon-reload
```

## Advanced configuration

NFS is comprised of several services, both on the server and the client. Each one of these services can have its own default configuration, and depending on the Ubuntu Server release you have installed, this configuration is done in different files, and with a different syntax.

All NFS related services read a single configuration file: `/etc/nfs.conf`. This is an INI-style config file, see the {manpage}`nfs.conf(5)` manual page for details. Furthermore, there is a `/etc/nfs.conf.d` directory which can hold `*.conf` snippets that can override settings from previous snippets or from the `nfs.conf` main config file itself.

There is a new command-line tool called {manpage}`nfsconf(8)` which can be used to query or even set configuration parameters in `nfs.conf`. In particular, it has a `--dump` parameter which will show the effective configuration including all changes done by `/etc/nfs.conf.d/*.conf` snippets.

## Restarting NFS services

Since NFS is comprised of several individual services, it can be difficult to determine what to restart after a certain configuration change.

The tables below summarize all available services, which "meta" service they are linked to, and which configuration file each service uses.

| Service       | `nfs-utils.service` | `nfs-server.service` | config file               |
| ------------- | ------------------- | -------------------- | ------------------------- |
| `nfs-blkmap`  | PartOf              |                      | `nfs.conf`                |
| `nfs-mountd`  |                     | BindsTo              | `nfs.conf`                |
| `nfsdcld`     |                     |                      |                           |
| `nfs-idmapd`  |                     | BindsTo              | `nfs.conf`, `idmapd.conf` |
| `rpc-gssd`    | PartOf              |                      | `nfs.conf`                |
| `rpc-statd`   | PartOf              |                      | `nfs.conf`                |
| `rpc-svcgssd` | PartOf              | BindsTo              | `nfs.conf`                |

For example, `systemctl restart nfs-server.service` will restart `nfs-mountd`, `nfs-idmapd` and `rpc-svcgssd` (if running). On the other hand, restarting `nfs-utils.service` will restart `nfs-blkmap`, `rpc-gssd`, `rpc-statd` and `rpc-svcgssd`.

Of course, each service can still be individually restarted with the usual `systemctl restart <service>`.

The {manpage}`nfs.systemd(7)` manual page has more details on the several systemd units available with the NFS packages.


## NFS with Kerberos

Kerberos with NFS adds an extra layer of security on top of NFS. It can be just a stronger authentication mechanism, or it can also be used to sign and encrypt the NFS traffic.

This section will assume you already have setup a Kerberos server, with a running KDC and admin services. Setting that up is explained elsewhere in the Ubuntu Server Guide.

### NFS server (using Kerberos)

The NFS server will have the usual `nfs-kernel-server` package and its dependencies, but we will also have to install Kerberos packages. The Kerberos packages are not strictly necessary, as the necessary keys can be copied over from the KDC, but it makes things much easier.

For this example, we will use:
- `.vms` {term}`DNS` domain
- `VMS` Kerberos realm
- `nfs-server.vms` for the NFS server
- `nfs-client.vms` for the NFS client
- `ubuntu/admin` principal has admin privileges on the KDC

Adjust these names according to your setup.

First, install the `krb5-user` package:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install krb5-user
```

Then, with an admin principal, let's create a key for the NFS server:

```{terminal}
:copy:
:user:
:host:
:dir:
kadmin -p ubuntu/admin -q "addprinc -randkey nfs/nfs-server.vms"
```

And extract the key into the local keytab:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo kadmin -p ubuntu/admin -q "ktadd nfs/nfs-server.vms"

Authenticating as principal ubuntu/admin with password.
Password for ubuntu/admin@VMS:
Entry for principal nfs/nfs-server.vms with kvno 2, encryption type aes256-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
Entry for principal nfs/nfs-server.vms with kvno 2, encryption type aes128-cts-hmac-sha1-96 added to keytab FILE:/etc/krb5.keytab.
```

Confirm the key is available:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo klist -k

Keytab name: FILE:/etc/krb5.keytab
KVNO Principal
---- --------------------------------------------------------------------------
    2 nfs/nfs-server.vms@VMS
    2 nfs/nfs-server.vms@VMS
```

Now install the NFS server:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nfs-kernel-server
```

This will already automatically start the Kerberos-related nfs services, because of the presence of `/etc/krb5.keytab`.

If you had this package already installed, and were just enabling Kerberos for the first time, then at this point the NFS services should be restarted, so that the Kerberos-related NFS services are also started:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl restart nfs-server
```

Now populate `/etc/exports`, restricting the exports to krb5 authentication. For example, exporting `/storage` using `krb5p`:

```text
/storage *(rw,sync,no_subtree_check,sec=krb5p)
```

Refresh the exports:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo exportfs -rav

exporting *:/storage
```

The security options are explained in the {manpage}`exports(5)` manual page, but generally they are:
- `krb5`: use Kerberos for authentication only (non-auth traffic is in clear text)
- `krb5i`: use Kerberos for authentication and integrity checks (non-auth traffic is in clear text)
- `krb5p`: use Kerberos for authentication, integrity and privacy protection (non-auth traffic is encrypted)

### NFS client (using Kerberos)

The NFS client has a similar set of steps. First we will prepare the client's keytab, so that when we install the NFS client package it will start the extra Kerberos services automatically just by detecting the presence of the keytab:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install krb5-user
```

To allow the `root` user to mount NFS shares via Kerberos without a password, we have to create a host key for the NFS client:

```{terminal}
:copy:
:user:
:host:
:dir:
kadmin -p ubuntu/admin -q "addprinc -randkey host/nfs-client.vms"
```

And extract it:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo kadmin -p ubuntu/admin -q "ktadd host/nfs-client.vms"
```

Now install the NFS client package:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install nfs-common
```

If you had this package already installed, and were just enabling Kerberos for the first time, then at this point the NFS services should be restarted, so that the Kerberos-related NFS services are also started:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl restart nfs-client.target
```

And you should be able to do your first NFS Kerberos mount:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo mount nfs-server:/storage /mnt
```

This setup is using a so called *machine credential*, which means the above mount command works without having a Kerberos ticket. The `klist` will show no tickets:

```sh
# mount nfs-server:/storage /mnt
# ls -l /mnt/*
-rw-r--r-- 1 root root 0 Apr  5 14:50 /mnt/hello-from-nfs-server.txt
# klist
klist: No credentials cache found (filename: /tmp/krb5cc_0)
```

Notice the above was done with `root`. Let's try accessing that existing mount with the `ubuntu` user, without acquiring a Kerberos ticket:

```sh
# sudo -u ubuntu -i
$ ls -l /mnt/*
ls: cannot access '/mnt/*': Permission denied
```

The `ubuntu` user will only be able to access that mount if they have a Kerberos ticket:

```{terminal}
:copy:
:user:
:host:
:dir:
kinit

Password for ubuntu@VMS: 
```
```{terminal}
:copy:
:user:
:host:
:dir:
ls -l /mnt/*

-rw-r--r-- 1 root root 0 Apr  5 14:50 /mnt/hello-from-nfs-server.txt
```

And now we have not only the TGT, but also a ticket for the NFS service:

```{terminal}
:copy:
:user:
:host:
:dir:
klist

Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: ubuntu@VMS

Valid starting     Expires            Service principal
04/05/22 17:48:50  04/06/22 03:48:50  krbtgt/VMS@VMS
        renew until 04/06/22 17:48:48
04/05/22 17:48:52  04/06/22 03:48:50  nfs/nfs-server.vms@
        renew until 04/06/22 17:48:48
        Ticket server: nfs/nfs-server.vms@VMS
```

One drawback of using a machine credential for mounts done by the `root` user is that you need a persistent secret (the `/etc/krb5.keytab` file) in the filesystem. Some sites may not allow such a persistent secret to be stored in the filesystem. An alternative is to use `rpc.gssd`'s `-n` option. From {manpage}`rpc.gssd(8)`:

- `-n`: when specified, UID 0 is forced to obtain user credentials which are used instead of the local system's machine credentials.

When this option is enabled and `rpc.gssd` restarted, then even the `root` user will need to obtain a Kerberos ticket to perform an NFS Kerberos mount.

:::{warning}
Note that this prevents automatic NFS mounts via `/etc/fstab`, unless a Kerberos ticket is obtained before.
:::

This option is controlled in `/etc/nfs.conf` in the `[gssd]` section:

```ini
[gssd]
use-machine-creds=0
```

After you restart the service with `sudo systemctl restart rpc-gssd.service`, the `root` user won't be able to mount the NFS Kerberos share without obtaining a ticket first.

## Upgrading from Ubuntu 20.04 LTS and earlier

Earlier Ubuntu releases used the traditional configuration mechanism for the NFS services via `/etc/defaults/` configuration files. These are `/etc/default/nfs-common` and `/etc/default/nfs/kernel-server`, and were basically used to adjust the command-line options given to each daemon.

Each file has a small explanation about the available settings.

:::{warning}
The `NEED_*` parameters have no effect on systemd-based installations, like Ubuntu 20.04 LTS (Focal) and Ubuntu 18.04 LTS (Bionic).
In those systems, to control whether a service should be running or not, use `systemctl enable` or `systemctl disable`, respectively.
:::

Ubuntu 22.04 LTS (Jammy) and later releases have a new configuration file format for the NFS packages. Instead of multiple files sourced by startup scripts from `/etc/default/nfs-*`, there is one main configuration file in `/etc/nfs.conf`, with an INI-style syntax.

When upgrading from Ubuntu 20.04 LTS (Focal) and earlier, the following will happen:

* a default `/etc/nfs.conf` configuration file will be installed
* if the `/etc/default/nfs-*` files have been modified, a conversion script will run and create `/etc/nfs.conf.d/local.conf` with the local modifications.

If this conversion script fails, then the package installation will fail. This can happen if the `/etc/default/nfs-*` files have an option that the conversion script wasn't prepared to handle, or a syntax error for example. In such cases, please [file a bug for the nfs-utils package](https://bugs.launchpad.net/ubuntu/+source/nfs-utils/+filebug).

The conversion tool can be run manually to gather more information about the error: it's in `/usr/share/nfs-common/nfsconvert.py` and must be run as `root`.

If all goes well, as it should in most cases, the system will have `/etc/nfs.conf` with the defaults, and `/etc/nfs.conf.d/local.conf` with the changes. You can merge these two together manually, and then delete `local.conf`, or leave it as is. Just keep in mind that `/etc/nfs.conf` is not the whole story: always inspect `/etc/nfs.conf.d` as well, as it may contain files overriding the defaults.

You can always run `nfsconf --dump` to check the final settings, as it merges together all configuration files and shows the resulting non-default settings.

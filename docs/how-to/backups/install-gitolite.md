---
myst:
  html_meta:
    description: Set up Gitolite for hosting and managing git repositories for collaboration, using fine-grained access control and SSH key authentication.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(install-gitolite)=
# How to set up Gitolite

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/storage/backups/install-gitolite).
:::

{term}`Gitolite` allows you to setup git hosting on a central server, with fine-grained access control and many more powerful features.

You can use your served repositories as `git remote` in the form of `git@yourserver:some/repo/path`.

Gitolite stores ["bare git"](https://git-scm.com/docs/gitglossary#Documentation/gitglossary.txt-aiddefbarerepositoryabarerepository) repositories at a location of your choice, usually `/home/git`.
It has its independent user realm, each user is created by assigning their {term}`SSH-key`.
The repositories itself are owned by one system user of your choice, usually `git`.

## Install a Gitolite server

Gitolite can be installed with the following command.

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install gitolite3
```

The install automation will ask for a path or content of your `admin` SSH key.
For a better control & understanding of your setup we recommend to leave that prompt empty (so you can use `git` as the username instead of the default `gitolite3`, and customize the storage path).


## Configure Gitolite

Gitolite stores its configuration in a git repository (called `gitolite-admin`), so there's no configuration in `/etc`.
This configuration repository manages all other git repositories, users and their permissions.

Create a `git` user for Gitolite to use for the service (you can adjust the git repository storage path as the `--home` directory):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo useradd --system --home /home/git --create-home git
```

To access the config repository, we now register the administrator's public {term}`SSH-key` to Gitolite.
If you have not yet configured an SSH key, refer to the section on {ref}`SSH keys in our OpenSSH guide <openssh-server>`.

We copy it to `/tmp` so our new `git` user is allowed to read the file to import it.
Please adjust the path to the desired admin user's {term}`SSH-key` (and algorithm, like `id_rsa.pub`).


```{terminal}
:copy:
:user:
:host:
:dir:
cp ~/.ssh/id_ed25519.pub /tmp/admin.pub
```

As the `git` user, proceed to import the administrator's key into Gitolite (it will get the `admin` username due to that key's filename).

```{terminal}
:copy:
:user:
:host:
:dir:
sudo -i -u git gitolite setup -pk /tmp/admin.pub
```

This command creates several files in `git`'s home directory:

- A global config in `~git/.gitolite.rc`
- `~git/projects.list` as repository overview
- `~git/.ssh/authorized_keys` with `command=` to force running Gitolite in `ssh` connections
  - Later it will contain the `ssh` public key for each user you configured
- The 'bare' management repository in `~git/repositories/gitolite-admin.git`
- `~git/.gitolite`: current configuration, logs, and latest state of `gitolite-admin`

You should not change these files - as they are managed through a cloned copy of `gitolite-admin` (see below).

To try if the setup worked, try `ssh` as the user owning the admin key we just added, so see the _Gitolite repository overview_:

```{terminal}
:copy:
:user:
:host:
:dir:
ssh git@$yourserver

hello admin, this is git@your-gitolite-server running gitolite3

 R W	gitolite-admin
 R W	testing
```


## Managing Gitolite users and repositories

To configure Gitolite users, repositories and permissions, clone the configuration repository.
`$yourserver` can be an IP address, hostname, or just `localhost` for your current machine.

```{terminal}
:copy:
:user:
:host:
:dir:
git clone git@$yourserver:gitolite-admin.git
```

To apply configuration change, commit them in the repository and **push the changes** back to the server with:

```{terminal}
:copy:
:user:
:host:
:dir:
git commit
```
```{terminal}
:copy:
:user:
:host:
:dir:
git push
```

The `gitolite-admin` contains two subdirectories:
- **`keydir`** (which contains the list of users' public SSH keys)
- **`conf`** (which contains configuration files)


### Adding a Gitolite user

Gitolite users are virtual - they are not a system username (from {term}`nsswitch <NSS>`).

Obtain their SSH public key (from their machine in `~user/.ssh/id_<name>.pub`) and add it to the `keydir` directory as `<desired-username>.pub` in the `gitolite-admin` repository, then commit and push the changes.


### Deleting a Gitolite user

You only need to delete their public key files in the `gitolite-admin` repository under `keydir/`.
Commit and push the changes.

### Managing repositories

To manage repositories and groups, change the `gitolite-admin` repository in `conf/gitolite.conf`.
You can specify the list of repositories followed by some access rules.
When you commit and push your changes, gitolite applies them.


### Example configuration

```text
# Gitolite config
# Users are created by having their public key in keydir/$username.pub

# Group creation
@bestproject          = name1 name2
@projectwatchers      = name3 @bestproject

# This repo itself
repo    gitolite-admin
        RW+     =   admin
        R       =   alice

# A repo with access to anybody
repo    testing
        RW+     = @all

# A repo with special privileges, to tags and branches
repo    some/awesome/project
        RW                      =   alice @bestproject
        RW+                     =   bob
        RW+   dev/              =   @bestproject
        R                       =   @projectwatchers carol
# bestproject members and alice can push code (but not force-push)
# bestproject members can force-push branches starting with dev/
# bob can forcepush anything
# projectwatchers and carol have readonly access
```

For more advanced permission configuration (restricting tags, branches, ...), please see the examples in the upstream documentation [page 1](https://gitolite.com/gitolite/conf.html) and [page 2](https://gitolite.com/gitolite/conf-2.html).


## Using your server

Now you can use your newly set up Gitolite server as a regular `git remote`.

Once a user is created and has permissions, they can access the repositories.

As a fresh clone:

```{terminal}
:copy:
:user:
:host:
:dir:
git clone git@$server:some/awesome/project.git
```

Or as a remote to an existing repository:

```{terminal}
:copy:
:user:
:host:
:dir:
git remote add $somename git@$server:some/awesome/project.git
```

## Further reading

- [Gitolite's code repository](https://github.com/sitaramc/gitolite) provides access to source code
- [Gitolite's documentation](https://gitolite.com/gitolite/) includes more detailed configuration guides and a "fool-proof setup", with how-tos for common tasks
- Gitolite's maintainer has written a book, [Gitolite Essentials](https://www.packtpub.com/en-us/product/gitolite-essentials-9781783282388), for more in-depth information about the software
- General information about `git` itself can be found at the [Git homepage](https://git-scm.com/)

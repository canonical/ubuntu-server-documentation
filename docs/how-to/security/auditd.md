---
myst:
  html_meta:
    description: Install auditd on Ubuntu Server, find where audit events are logged, and monitor user, group, password, and AppArmor events.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(auditd)=
# Audit system events with auditd

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/system-management/system-services/auditd).
:::

The Linux kernel includes an audit subsystem that records security-relevant events, such as {term}`AppArmor` denials, logins, and changes to user accounts. The {manpage}`auditd(8)` daemon collects these events and processes them, and the `auditd` package provides tools to define what is recorded and to search the results.

This guide shows how to install `auditd`, where audit events are logged, and how to monitor some common account and security events.

## Install auditd

Install the `auditd` package:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install auditd
```

The `auditd` service starts automatically.

:::{warning}
Expect a large increase in logged events as soon as you install `auditd`, even though it is configured with zero rules to begin with. When it starts, `auditd` enables kernel auditing, and from then on the system records audit events. For example, every login, `sudo` command, and cron job (through {term}`PAM`), and every systemd service start and stop.

Many of these events are hardwired: they're generated regardless of the audit rules you load, so an empty rule set doesn't prevent them. To stop recording specific types of events, see {ref}`auditd-exclude-events`.
:::

## Where audit events are logged

Audit events are generated once auditing is enabled in the kernel. Where they end up after that varies. If there is nothing specifically consuming these events, they get sent to the kernel log where they are subject to rate limiting, which means some events can get lost.

Examples of audit event consumers are `systemd-journald`, via the `systemd-journald-audit.socket` unit, and the `auditd` daemon. If either, or both, are running, they will receive a copy of the audit events and process them.

| Kernel audit status | Consumers | Audit messages destination |
|---|---|---|
| disabled | None | Kernel log: just normal kernel events, including AppArmor messages |
| enabled | None | Kernel log: `dmesg`, `journalctl -k`, and `/var/log/kern.log` (rate-limited: messages can be lost) |
| enabled | `systemd-journald-audit.socket` | Kernel log *and* systemd journal: `journalctl _TRANSPORT=audit` |
| enabled | `auditd` | Kernel log: None; `/var/log/audit/audit.log` |

:::{note}
The kernel log stops receiving audit events when `auditd` is running because `auditd` registers itself as the primary (unicast) consumer, whereas `systemd-journald` registers as a multicast consumer.
:::

The kernel limits how many audit messages it writes to the kernel log, and drops the rest. When this happens, the kernel log shows a message such as `kauditd_printk_skb: 85 callbacks suppressed`. Don't rely on the kernel log for a complete record of audit events.

If you enable the `systemd-journald-audit.socket` unit, `systemd-journald` also enables kernel auditing when it (re)starts, even if `auditd` isn't installed. This produces the same increase in logged events as installing `auditd`.

(auditd-basic-concepts)=
## Basic concepts

The following concepts help you understand when events are recorded, and how to read the output of `ausearch` and the audit log.

(auditd-audit-states)=
### Audit states

Kernel auditing is in one of three states, which `sudo auditctl -s` shows in the `enabled` field:

`enabled 0`
: Disabled. The kernel still generates some of its own events, such as AppArmor events, and doesn't apply any audit rules that might be loaded. This is the kernel default, and it can be overridden with `audit=1` in the kernel command line. A userspace program like `auditd` can enable it later during boot, though.

`enabled 1`
: Enabled. Audit events are generated normally, and subject to the loaded rules (note that rules can also be used to exclude events). `auditd` enables auditing when it starts. You can switch between `0` and `1` at any time with `sudo auditctl -e 0` and `sudo auditctl -e 1`, and loaded rules stay in place while auditing is disabled.

`enabled 2`
: Enabled and immutable. Auditing can't be disabled, and the audit rules can't be changed, until the system reboots. Attempts to change the configuration are denied and recorded. To use this state, see {ref}`auditd-lock`.

(auditd-events-and-records)=
### Events and records

A single audit event is often logged as several lines, called records. Each record has a type, and an audit event ID in `msg=audit(<timestamp>:<id>)` that identifies the event that the record belongs to. The event ID starts from 1 again after each reboot, so only the combination of timestamp and event ID is unique. All records with the same timestamp and event ID belong to the same event.

For example, these records in `/var/log/audit/audit.log`, shortened here, all belong to the event ID `558`, which is an AppArmor denial:

```text
type=AVC msg=audit(1796059637.028:558): apparmor="DENIED" operation="mknod" class="file" profile="/usr/sbin/chronyd" name="/auditdemo-denied" pid=7601 comm="touch" ...
type=SYSCALL msg=audit(1796059637.028:558): arch=c000003e syscall=257 success=no exit=-13 ... auid=1000 uid=0 ... ses=1 comm="touch" exe="/usr/lib/cargo/bin/coreutils/touch" ...
type=CWD msg=audit(1796059637.028:558): cwd="/home/ubuntu"
type=PATH msg=audit(1796059637.028:558): item=0 name="/" inode=2 dev=08:01 mode=040755 ... nametype=PARENT ...
type=PROCTITLE msg=audit(1796059637.028:558): proctitle=746F756368002F617564697464656D6F2D64656E696564
```

The `AVC` record describes the AppArmor decision, and the other records describe what triggered it: the system call (`SYSCALL`), the working directory (`CWD`), the file path involved (`PATH`), and the full command line, encoded in hexadecimal (`PROCTITLE`).

`ausearch` shows all the records of each matching event together, and separates events with a `----` line. To show a single event, pass its event ID to the `-a` option:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -a 558 -i
```

(auditd-login-uid)=
### Login user ID

Each process has a login user ID, recorded in the `auid` field. It's set when a user logs in, for example through SSH or on the console, by the {manpage}`pam_loginuid(8)` module, and all processes started from that login inherit it. Unlike the `uid` field, the login user ID doesn't change when the user switches to another user with `sudo` or `su`. This lets you trace an action back to the user who logged in.

In the previous example, the user with ID `1000` ran `touch` with `sudo`: `uid=0` shows that the command ran as `root`, and `auid=1000` shows who ran it. The `ses` field identifies the login session, so you can group the events from the same login.

Processes that don't come from a login, such as services started by systemd, have no login user ID. Their `auid` is `4294967295`, which `ausearch -i` shows as `unset`.

### Rules

The next section will introduce rules, which control what events are recorded. The rules are loaded into the kernel, and the kernel applies them to each event it generates. The rules can also be used to exclude events from being recorded, as described in {ref}`auditd-exclude-events`.

Of particular importance is rule ordering: first match wins. Therefore the rules files should be prefixed by a number, so that the files are loaded in a predictable order. The upstream audit documentation suggests this grouping:

  * 10 - Kernel and `auditctl` configuration
  * 20 - Rules that could match general rules - but we want a different match (override)
  * 30 - Main rules
  * 40 - Optional rules
  * 50 - Server Specific rules
  * 70 - System local rules
  * 90 - Finalize (immutable)

For our examples, we will use the 50- prefix for rules that are specific to our server, 20- for the exclusions, and the 99- prefix for the rule that locks the configuration.

(auditd-examples)=
## Examples

The following examples show how to record and search for some common account and security events.

### Monitor user and group changes

The user management tools, such as {manpage}`useradd(8)`, {manpage}`usermod(8)` and {manpage}`passwd(1)`, report their changes to the audit system directly, so you don't need any rules to record them. To search for these events, pass the event type to `ausearch` with the `-m` option. The `-i` option translates numeric values, such as user IDs, into names.

To find users being added:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m ADD_USER -i

----
type=ADD_USER msg=audit(11/30/26 17:27:16.844:511) : pid=7567 uid=root auid=ubuntu ses=1 subj=unconfined msg='op=add-user acct=auditdemo exe=/usr/sbin/useradd hostname=? addr=? terminal=? res=success'
```

Here, `uid=root` and `auid=ubuntu` show that the user `ubuntu` ran `useradd` with `sudo`, as described in {ref}`auditd-login-uid`.

To find changes to group membership, such as `usermod -aG` or `gpasswd -a`, search for `USER_MGMT` events, whose `op` field shows the change made (for example, `op=add-user-to-group`):

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m USER_MGMT -i

----
type=USER_MGMT msg=audit(11/30/26 17:27:16.931:535) : pid=7580 uid=root auid=ubuntu ses=1 subj=unconfined msg='op=add-user-to-group grp=auditgrp acct=auditdemo exe=/usr/sbin/usermod hostname=? addr=? terminal=? res=success'
----
type=USER_MGMT msg=audit(11/30/26 17:27:16.969:547) : pid=7587 uid=root auid=ubuntu ses=1 subj=unconfined msg='op=delete-user-from-group grp=auditgrp acct=auditdemo exe=/usr/bin/gpasswd hostname=? addr=? terminal=? res=success'
```

To find local password changes:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m USER_CHAUTHTOK -i
```

You can limit any search to a time period with the `-ts` option, for example `-ts today`, `-ts boot` or `-ts recent` (the last ten minutes).

### Watch the account files

The events in the previous section are only generated when the account files are changed through the user management tools. To also record changes made by other means, such as a text editor, add watch rules for the account files.

Create the file `/etc/audit/rules.d/50-identity.rules` with the following content:

```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/gshadow -p wa -k identity
```

Each line watches a file for writes (`w`) and attribute changes (`a`), and tags any matching events with the key `identity`. See {manpage}`audit.rules(7)` for the full rule syntax.

Load the rules with {manpage}`augenrules(8)`, and then list the active rules with {manpage}`auditctl(8)` to confirm they're loaded:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo augenrules --load
```

The command prints the status of the audit system, and might also print `Old style watch rules are slower`. This warning refers to the `-w` rule syntax, and doesn't prevent the rules from loading.

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl -l

-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/gshadow -p wa -k identity
```

To search for events matching these rules, use the `-k` option with the key:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -k identity -i
```

### Track changes to sudoers

The `/etc/sudoers` file and the files in `/etc/sudoers.d` control who can run commands as `root` with `sudo`. A user who can already become `root` can change these files directly, instead of using the `visudo` command ({manpage}`visudo-rs(8)`). To find out who changed them and how, add watch rules for them.

Create the file `/etc/audit/rules.d/50-sudoers.rules` with the following content:

```text
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d/ -p wa -k sudoers
```

The second rule watches the directory, so it records changes to any file in it. Load the rules:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo augenrules --load
```

For example, suppose that the user `alice` logs in through SSH, runs `sudo -i` to become `root`, and then appends a line to `/etc/sudoers`. The following steps show how to trace this.

First, find out whether someone changed `/etc/sudoers`, and who it was. The `--format text` option prints a one-line summary of each event:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -k sudoers --format text

At 18:04:57 11/30/26 alice, acting as root, successfully opened-file /etc/sudoers using bash
```

This shows that `alice` opened `/etc/sudoers` for writing while acting as `root`: the summary shows the login user ID first, followed by the user ID that the command ran as. The audit system records that the file was written, not what changed in it.

To see the details of the change, search for the same key without `--format text`. In the `SYSCALL` record of the event, shortened here, the `ses` field shows the login session that the change was made in:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -k sudoers -i

...
type=SYSCALL msg=audit(11/30/26 18:04:57.462:460) : arch=x86_64 syscall=openat success=yes exit=3 ... auid=alice uid=root ... tty=pts5 ses=5 comm=bash exe=/usr/bin/bash subj=unconfined key=sudoers
```

Next, find out how `alice` got there, by listing all events from that login session:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch --session 5 --format text

At 18:04:51 11/30/26 alice, acting as root, successfully triggered-unknown-audit-rule using /usr/lib/openssh/sshd-session
At 18:04:51 11/30/26 alice, acting as root, successfully started-session ssh using /usr/lib/openssh/sshd-session
At 18:04:51 11/30/26 alice, acting as root, successfully acquired-credentials alice using /usr/lib/openssh/sshd-session
At 18:04:51 11/30/26 alice successfully logged-in /dev/pts/4 using /usr/lib/openssh/sshd-session
At 18:04:55 11/30/26 alice successfully authenticated alice using /usr/lib/cargo/bin/sudo
At 18:04:55 11/30/26 alice successfully was-authorized alice using /usr/lib/cargo/bin/sudo
At 18:04:55 11/30/26 alice successfully refreshed-credentials root using /usr/lib/cargo/bin/sudo
At 18:04:55 11/30/26 alice successfully started-session /dev/pts/4 using /usr/lib/cargo/bin/sudo
At 18:04:57 11/30/26 alice, acting as root, successfully opened-file /etc/sudoers using bash
At 18:04:58 11/30/26 alice successfully ended-session /dev/pts/4
At 18:04:59 11/30/26 alice, acting as root, successfully ended-session ssh
At 18:04:59 11/30/26 alice, acting as root, successfully disposed-credentials alice using /usr/lib/openssh/sshd-session
```

The output shows the whole sequence: `alice` logged in through SSH, `sudo` authenticated her and started a session as `root`, she changed `/etc/sudoers`, and then she logged out.

Session IDs start from 1 again after each reboot. If the audit logs cover more than one boot, limit the search to the time of the change with the `-ts` and `-te` options.

Finally, to find where `alice` logged in from, search the session for the `USER_LOGIN` event, whose `addr` field shows the address of the SSH client:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch --session 5 -m USER_LOGIN -i

----
type=USER_LOGIN msg=audit(11/30/26 18:04:51.732:455) : pid=3520 uid=root auid=alice ses=5 subj=unconfined msg='op=login id=alice exe=/usr/lib/openssh/sshd-session hostname=10.0.10.200 addr=10.0.10.200 terminal=/dev/pts/4 res=success'
```

### Monitor AppArmor events

AppArmor reports its decisions to the audit system as `AVC` events, so you don't need any rules to record them. To find AppArmor events:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m AVC -i
```

To show only denials, filter the output for `apparmor=DENIED`:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m AVC -i | grep apparmor=DENIED

type=AVC msg=audit(11/30/26 17:27:17.028:558) : apparmor=DENIED operation=mknod class="file" profile=/usr/sbin/chronyd name=/auditdemo-denied pid=7601 comm=touch requested_mask=c denied_mask=c fsuid=root ouid=root
```

For more information about AppArmor, see {ref}`apparmor`.

(auditd-exclude-events)=
### Exclude events from the logs

Some types of events are recorded in large numbers, and you might not need them. To stop recording them, add rules to the exclude filter. This also works for the hardwired events that are recorded even without any rules. The kernel discards excluded events before it sends them anywhere, so they don't appear in the audit log, the journal, or the kernel log.

:::{caution}
Only exclude events that you're sure you don't need. Excluded events are never recorded, so they can't be recovered later. Some security standards require you to keep certain events, such as logins.
:::

For example, on a server with many cron jobs, cron can fill the logs. Every time cron runs a job, it opens a session for it through PAM, and each job run produces several events. To list the events from cron:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -x /usr/sbin/cron --format text

At 18:32:01 11/30/26 system, acting as root, successfully was-authorized root using /usr/sbin/cron
At 18:32:01 11/30/26 system, acting as root, successfully acquired-credentials root using /usr/sbin/cron
At 18:32:01 11/30/26 root successfully triggered-unknown-audit-rule using /usr/sbin/cron
At 18:32:01 11/30/26 root successfully started-session cron using /usr/sbin/cron
At 18:32:01 11/30/26 root successfully refreshed-credentials root using /usr/sbin/cron
At 18:32:01 11/30/26 root successfully disposed-credentials root using /usr/sbin/cron
At 18:32:01 11/30/26 root successfully ended-session cron
...
```

These seven events come from a single run of one job. To find out which programs produce the most events on your system, run `sudo aureport -x --summary -i`.

To exclude all events from cron, create the file `/etc/audit/rules.d/20-exclude-cron.rules` with the following content:

```text
-a always,exclude -F exe=/usr/sbin/cron
```

The `exe` field matches the program that generates the event, so this rule excludes all the events that are directly emitted by cron, whatever their type. The commands that the jobs run aren't affected: events from them are still recorded.

Load the rules:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo augenrules --load
```

To exclude only some types of events, add the `msgtype` field. A rule only matches when all of its `-F` fields match, so use a separate rule for each type. For example, the following rules exclude only the account and credential events from cron, and keep the session events:

```text
-a always,exclude -F msgtype=USER_ACCT -F exe=/usr/sbin/cron
-a always,exclude -F msgtype=CRED_ACQ -F exe=/usr/sbin/cron
-a always,exclude -F msgtype=CRED_REFR -F exe=/usr/sbin/cron
-a always,exclude -F msgtype=CRED_DISP -F exe=/usr/sbin/cron
```

See {manpage}`auditctl(8)` for the other fields that you can use in exclude rules.

(auditd-useful-commands)=
## Useful ausearch and aureport commands

Use `ausearch` to find individual events, and `aureport` to summarize them. Both read the current and rotated audit logs. Add the `-i` option to show names instead of numeric values, such as user names instead of user IDs.

The following `ausearch` options select which events to show:

| Option | Shows events |
|---|---|
| `-ts today` | From midnight onwards. Other keywords include `recent` (the last ten minutes), `boot`, `yesterday`, `this-week` and `this-month` |
| `-ts 11/30/26 18:00:00 -te 11/30/26 18:10:00` | Between two times. The date format depends on your locale: run `date '+%x'` to check it |
| `-m USER_LOGIN,USER_AUTH` | Of the given types |
| `-k sudoers` | That match the audit rules with the given key |
| `-f /etc/shadow` | That involve the given file |
| `-x /usr/sbin/useradd` | From the given program |
| `-ul alice` | With the given login user ID, which doesn't change with `sudo` or `su` |
| `-ua alice` | Where the login user ID, the user ID, or the effective user ID matches |
| `--session 5` | From the given login session |
| `-a 558` | With the given event ID |
| `--success no` | That failed, such as denied file access or failed authentication |

User names only work for users that still exist. To search for a user that has been deleted, use their user ID, for example `-ua 1001`.

Options can be combined, and an event must match all of them. For example, to find the failed authentication attempts of today:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -m USER_AUTH --success no -ts today -i
```

To show a one-line summary of each event instead of its records, add `--format text`. To export events for use in other tools, use `--format csv`.

The following `aureport` commands show reports. They also accept the `-ts` and `-te` options to limit the report to a time range:

| Command | Shows |
|---|---|
| `aureport` | A summary of the audit logs, such as the number of logins, failed authentications, and account changes |
| `aureport -l` | Logins |
| `aureport -au --failed` | Failed authentication attempts |
| `aureport -m` | Changes to user accounts, groups, and passwords |
| `aureport -f` | File access events, such as those recorded by watch rules |
| `aureport --avc` | AppArmor events |
| `aureport --event --summary` | The number of events of each type |
| `aureport -x --summary` | The number of events from each program |
| `aureport -k --summary` | The number of events for each rule key |
| `aureport -u --summary` | The number of events for each login user ID |

To create a report from the results of a search, pass the raw output of `ausearch` to `aureport`. For example, to list the file access events recorded by the `sudoers` rules:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo ausearch -k sudoers --raw | sudo aureport -f -i
```

See {manpage}`ausearch(8)` and {manpage}`aureport(8)` for all the options.

(auditd-log-rotation)=
## Configure audit log rotation

Unlike most log files on Ubuntu, the audit logs aren't rotated by {manpage}`logrotate(8)`, and there's no `logrotate` configuration for them in `/etc/logrotate.d`. Instead, `auditd` rotates its own logs, following the settings in `/etc/audit/auditd.conf`. To change how the audit logs are rotated, edit these settings rather than adding a `logrotate` configuration.

By default, `auditd` rotates the log based on its size, with the following settings:

```text
max_log_file = 8
max_log_file_action = ROTATE
num_logs = 5
```

When `/var/log/audit/audit.log` reaches `max_log_file` MiB, `auditd` renames it to `audit.log.1`, renames any older logs to `audit.log.2`, `audit.log.3`, and so on, and starts a new log. It keeps `num_logs` files, including the current one, and deletes the oldest, so with a setting of `5`, the oldest file will be `audit.log.4`. The rotated logs aren't compressed, and `ausearch` searches them as well as the current log.

If you make changes to `/etc/audit/auditd.conf`, tell `auditd` to reload its configuration:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl --signal reload
```

To rotate the log immediately, regardless of its size:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl --signal rotate
```

:::{note}
In Ubuntu 22.04 LTS, `auditctl` doesn't accept the `reload` and `rotate` keywords. Use the signal names instead: `sudo auditctl --signal HUP` to reload the configuration, and `sudo auditctl --signal USR1` to rotate the log.
:::

(auditd-lock)=
## Lock the audit configuration

To prevent anyone, including `root`, from disabling auditing or changing the audit rules while the system is running, lock the audit configuration. This sets the immutable state described in {ref}`auditd-audit-states`, and any further changes require a reboot.

:::{warning}
Load and test your rules before you lock the configuration. Once it's locked, you can only fix an incorrect rule by rebooting after applying the fix.
:::

Create the file `/etc/audit/rules.d/99-finalize.rules` with the following content:

```text
-e 2
```

`augenrules` always places the `-e` option at the end of the rules it generates, so the lock applies after all other rules are loaded. Load the rules:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo augenrules --load
```

Confirm that the configuration is locked:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl -s | grep enabled

enabled 2
```

From now on, attempts to change the rules fail with errors such as `Error deleting rule (Operation not permitted)`. The lock is applied again at every boot, when the rules are loaded. You can still stop the `auditd` service, but kernel auditing stays enabled, and events go to the kernel log until `auditd` starts again.

To remove the lock, delete `/etc/audit/rules.d/99-finalize.rules`, and then reboot the system.

## Uninstall auditd

Removing `auditd` doesn't disable kernel auditing or unload any rules that are already loaded. Because `auditctl` is removed together with `auditd`, delete the rules and disable kernel auditing before you remove the package.

Delete all loaded rules:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl -D
```

Disable kernel auditing:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo auditctl -e 0
```

If the audit configuration is locked, as described in {ref}`auditd-lock`, these commands fail, and the rules and auditing stay active until you reboot the system.

To remove `auditd` but keep its configuration and logs:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt remove auditd
```

To also remove the configuration in `/etc/audit`, except the extra rules files you added, run the following command instead.

:::{warning}
Purging the package also deletes `/var/log/audit` and all the audit logs it contains.
:::

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt purge auditd
```

## Further reading

* [Linux Audit userspace project](https://github.com/linux-audit/audit-userspace)
* [Linux Audit documentation wiki](https://github.com/linux-audit/audit-documentation/wiki)
* [Ubuntu Security Guide](https://documentation.ubuntu.com/security/compliance/usg/), which can apply audit rules from compliance profiles such as the CIS Benchmarks
* Manual pages: {manpage}`auditd(8)`, {manpage}`auditd.conf(5)`, {manpage}`auditctl(8)`, {manpage}`audit.rules(7)`, {manpage}`augenrules(8)`, {manpage}`ausearch(8)`, {manpage}`aureport(8)`

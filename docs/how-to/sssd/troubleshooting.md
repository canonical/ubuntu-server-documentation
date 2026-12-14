---
myst:
  html_meta:
    description: Troubleshoot SSSD issues by adjusting debug levels, checking configuration, and using diagnostic tools like sssctl for problem resolution.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(troubleshooting-sssd)=
# Troubleshooting SSSD

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/identity-management/sssd/troubleshooting).
:::


Here are some tips to help troubleshoot SSSD.

## `debug_level`

The debug level of SSSD can be changed on-the-fly via `sssctl`, from the `sssd-tools` package:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install sssd-tools
```
```{terminal}
:copy:
:user:
:host:
:dir:
sssctl debug-level <new-level>
```

Or add it to the config file and restart SSSD:

```ini
[sssd]
config_file_version = 2
domains = example.com

[domain/example.com]
debug_level = 6
...
```

Either approach will yield more logs in `/var/log/sssd/*.log` and can help identify what is happening. The `sssctl` approach has the clear advantage of not having to restart the service.

## Caching

Caching is useful to speed things up, but it can get in the way big time when troubleshooting. It's useful to be able to remove the cache while chasing down a problem. This can also be done with the `sssctl` tool from the `sssd-tools` package.

You can either remove the whole cache:

```{terminal}
:copy:
:user:
:host:
:dir:
sssctl cache-remove

Creating backup of local data...
SSSD backup of local data already exists, override? (yes/no) [no] yes
Removing cache files...
SSSD= needs to be running. Start SSSD now? (yes/no) [yes] yes
```

Or just one element:

```{terminal}
:copy:
:user:
:host:
:dir:
sssctl cache-expire -u john
```

Or expire everything:

```{terminal}
:copy:
:user:
:host:
:dir:
sssctl cache-expire -E
```

## DNS

Kerberos is quite sensitive to {term}`DNS` issues. If you suspect something related to DNS, here are two suggestions:

### FQDN hostname

Make sure `hostname -f` returns a {term}`fully qualified domain name (FQDN) <FQDN>`. Set it in `/etc/hostname` if necessary, and use `sudo hostnamectl set-hostname <fqdn>` to set it at runtime.

### Reverse name lookup

You can try disabling a default reverse name lookup, which the `krb5` libraries do, by editing (or creating) `/etc/krb5.conf` and setting `rdns = false` in the `[libdefaults]` section:

```ini
[libdefaults]
rdns = false
```

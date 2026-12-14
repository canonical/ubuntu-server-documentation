---
myst:
  html_meta:
    description: "Reference documentation for additional Ubuntu Server tools including sudo-rs, tmux, and system utilities."
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(reference-other-tools)=
# Other tools

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/system-utilities/).
:::

Terminal Multiplexers can be a useful tool for system administrators who need to execute multiple sessions in one terminal or SSH connection.
They also tolerate detaching or disconnection from remote sessions.

* {ref}`Terminal Multiplexers <terminal-multiplexers>`

`pam_motd` is a PAM module that allows customized "Message Of The Day" (MOTD) messages to be shown.

* {ref}`pam_motd <pam-motd>`

`sudo-rs` is a safety-oriented and memory-safe implementation of `sudo` written in Rust.

* {ref}`sudo-rs <sudo-rs>`

```{toctree}
:hidden:

terminal-multiplexers <other-tools/terminal-multiplexers>
pam_motd <other-tools/pam-motd>
sudo-rs <other-tools/sudo-rs>
```

---
myst:
  html_meta:
    description: Understanding debugging tools on Ubuntu Server including debuginfod and debug symbols, as well as the use of eBPF for system analysis.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-debugging)=
# Debugging

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/performance/debugging/).
:::

These pages are for those interested in deeper debugging and analysis on an Ubuntu system.

* {ref}`About debuginfod <about-debuginfod>`
* {ref}`Debug symbol packages <debug-symbol-packages>`
* {ref}`Introduction to eBPF <introduction-to-ebpf>` discusses eBPF, which is a lightweight VM that runs in the kernel space
* {ref}`Kernel crash dump <kernel-crash-dump>` shows how to use the kernel crash dump utility

```{toctree}
:hidden:

About debuginfod <debugging/about-debuginfod>
Debug symbol packages <debugging/debug-symbol-packages>
Kernel crash dump <software/kernel-crash-dump>
eBPF <debugging/ebpf>
```

## Further reading

* External: [The Ubuntu Project documentation](https://documentation.ubuntu.com/project/contributors/debugging/)

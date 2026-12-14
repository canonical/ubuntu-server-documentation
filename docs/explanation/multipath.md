---
myst:
  html_meta:
    description: Understanding Device Mapper Multipathing for aggregating I/O paths between server nodes and storage arrays on Ubuntu Server.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(explanation-multipath)=
# Multipath

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/storage/multipath/).
:::

Device Mapper Multipathing (which we call "Multipath") allows you to create a single virtual device to aggregate different input/output (I/O) paths between server nodes and storage arrays.

## Introduction

* {ref}`Introduction to Device mapper multipathing <introduction-to-multipath>`

## Configuration

* {ref}`Configuration options and overview <configuring-multipath>`
* {ref}`Configuration examples <multipath-configuration-examples>`
* {ref}`Common tasks and procedures <common-multipath-tasks-and-procedures>`

```{toctree}
:hidden:

intro-to/multipath
Configuration options and overview <multipath/configuring-multipath>
Configuration examples <multipath/multipath-configuration-examples>
Common tasks and procedures <multipath/common-multipath-tasks-and-procedures>
```

---
myst:
  html_meta:
    description: "Complete reference documentation for Ubuntu Server, including glossary, system requirements, and technical specifications."
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(reference)=
# Ubuntu Server reference

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/).
:::

Our reference section is used for quickly checking what software and commands
are available, and how to interact with various tools.

* Our {ref}`reference-glossary` contains definitions for common terminology
  used in this documentation.
* Our {ref}`command-line-cheat-sheet` provides a quick reference for basic CLI commands.

```{toctree}
:hidden:
:titlesonly:

glossary
cli-cheatsheet
```

## Server installation

Although Ubuntu Server is flexible and designed to run on a wide range of 
hardware, you can refer to the following requirements page to see the
various architectures Ubuntu Server can be run on, and suggested minimal values
for memory and storage.

```{toctree}
:titlesonly:

installation/system-requirements
```

## High Availability

The recommended tool for managing High Availability Pacemaker clusters is now
`pcs`, as of 23.04 (Lunar). Here we provide a reference guide to help you
migrate from `crmsh` to `pcs`.

```{toctree}
:titlesonly:

high-availability
```

## Security

This section describes the security architecture of Ubuntu: its trust
boundaries, the mechanisms that protect them, and which of those mechanisms are
enabled by default.

```{toctree}
:titlesonly:

security-architecture
```

* For background on security concepts, refer to our
  {ref}`security explanations <explanation-security>`.
* For step-by-step instructions to configure security features, refer to our
  {ref}`security how-to guides <how-to-security>`.

## Other tools

This section contains suggestions of other useful tools for system
administrators.

```{toctree}
:titlesonly:

other-tools
```


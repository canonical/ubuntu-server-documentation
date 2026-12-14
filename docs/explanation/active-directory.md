---
myst:
  html_meta:
    description: Understanding Active Directory integration with Ubuntu Server including domain joining, authentication methods, and identity mapping.
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(explanation-active-directory-integration)=
# Active Directory integration

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/windows-integration/active-directory/).
:::

If you have a Microsoft Active Directory domain set up, you can join your Ubuntu Server to it.

## Introduction

```{toctree}
:titlesonly:

intro-to/AD-integration
```

## Configuration

This section will talk you through the options available and help you make the appropriate choices for your setup.

```{toctree}
:titlesonly:

Choosing an integration method <active-directory/choosing-an-integration-method>
Security identifiers (SIDs) <active-directory/security-identifiers-sids>
Identity Mapping (idmap) backends <active-directory/identity-mapping-idmap-backends>
The rid idmap backend <active-directory/the-rid-idmap-backend>
The autorid idmap backend <active-directory/the-autorid-idmap-backend>
```

## See also

* How-to: {ref}`how-to-active-directory-integration`

---
myst:
  html_meta:
    description: Join Ubuntu Server to Microsoft Active Directory domains and forests using Winbind with rid or autorid backends.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-active-directory-integration)=
# Active Directory integration

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/windows-integration/active-directory/).
:::

If you have a Microsoft Active Directory domain set up, you can join your Ubuntu Server to it. There are a number of choices you need to make about your setup before you can begin, so you may want to refer to our {ref}`AD integration explanations <explanation-active-directory-integration>` first.

```{toctree}
:titlesonly:

Prepare to join a domain <active-directory/join-a-domain-with-winbind-preparation>
Join a simple domain with the rid backend <active-directory/join-a-simple-domain-with-the-rid-backend>
Join a forest with the rid backend <active-directory/join-a-forest-with-the-rid-backend>
Join a forest with the autorid backend <active-directory/join-a-forest-with-the-autorid-backend>
```
    
## See also

* Explanation: {ref}`introduction-to-active-directory-integration`

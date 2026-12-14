---
myst:
  html_meta:
    description: "Learn about rock images, Ubuntu's OCI-compliant container images designed for secure, minimal, and production-ready deployments."
---

<!--
This page was synced with its new version in the new OS docs on Dec 9 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(about-rock-images)=
# About rock images

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/explanation/virtualization/containers/about-rock-images).
:::

A rock is an [Ubuntu-based container image](https://ubuntu.com/containers/rockcraft/docs/latest/explanation/rocks/). Rocks are [OCI-compliant](https://opencontainers.org/) and thus compatible with all popular container management tools (such as {term}`Docker` and Kubernetes) and container registries (such as Docker Hub and Amazon ECR). They are built to be secure and stable by design.

Rocks are [created using Rockcraft](https://ubuntu.com/containers/rockcraft/docs/latest/explanation/rockcraft/), which in turn [uses Chisel](https://ubuntu.com/containers/rockcraft/docs/latest/explanation/chisel/) to extract the relevant parts of Debian packages needed to form a minimal container image. By keeping rocks small and specific, their exposure to vulnerabilities is minimized.

Although rocks can be useful for anyone using containers, in the Ubuntu Server context they are particularly helpful for system administrators who want to use containers to manage their infrastructure. To find out how to run rocks on your server, refer to {ref}`our how-to guide <run-rocks-on-your-server>`. Alternatively, to find out more about rocks and Rockcraft, refer to the [official Rockcraft documentation](https://ubuntu.com/containers/rockcraft/docs/latest/).

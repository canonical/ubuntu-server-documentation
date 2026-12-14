---
myst:
  html_meta:
    description: Configure GPU support on Ubuntu Server including NVIDIA driver installation and virtual GPU (vGPU) setup with QEMU/KVM.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(how-to-graphics)=
# Graphics

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/graphical-interface/).
:::

## On-system GPU

```{toctree}
:titlesonly:

Install NVIDIA drivers <graphics/install-nvidia-drivers>
```

## Virtual GPU

A virtual GPU (vGPU) partitions a physical GPU to enable GPU-accelerated workloads in virtualized environments.

```{toctree}
:hidden:

vGPU with QEMU/KVM <graphics/gpu-virtualization-with-qemu-kvm>
```

* {ref}`Virtual GPU (vGPU) with QEMU/KVM <gpu-virtualization-with-qemu-kvm>`

---
title: VeloxOS Installation
description: Step-by-step installation guide for VeloxOS.
sidebar:
  order: 1
---

:::note[Work in Progress]
VeloxOS is actively moving to a **Fedora** base. Some installation steps, defaults, and tools described here may still evolve as builds mature.
:::

VeloxOS is being rebuilt on a **Fedora** foundation. Below is the standard path using the Live ISO, alongside an overview of early/custom setup notes while the new builds take shape.

---

## 1. Booting the VeloxOS Live ISO

When booting from your installation media:

1. Select the **VeloxOS Live Environment** from the boot menu and press **Enter**.
2. The system starts into the desktop session.

:::tip[Credentials]
If the live session asks for credentials or autologin is skipped, check the current build notes or use `veloxos` where prompted.
:::

---

## 2. Installing the System

The graphical installer guides you through the core setup:

1. **Language & Keyboard:** Select your preferred language, region, and keyboard layout.
2. **Storage & Partitioning:** Choose your target drive and partitioning layout according to your needs (for example, keeping a clean root layout or configuring swap/zRAM as appropriate for your setup).
3. **User Account:** Create your user account and set a strong password.
4. **Installation:** Confirm your choices and start the installation. Wait until the installer finishes without powering off early.

---

## 3. Custom & Early Build Workflows

While the Fedora-based architecture is being finalized, custom ISO builds and repository tooling are being refined iteratively rather than relying on older NixOS Flakes or system generations. Exact commands and repository paths will be documented clearly once public builds are ready.

---

## Post-Installation

1. Reboot the system and remove the installation media when prompted.
2. Log in with your user account and check for available system updates.
3. Review your preferred desktop settings, display scaling, and applications so the system fits your daily workflow.

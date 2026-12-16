---
title: First Steps & Package Management
description: Practical notes on installing software, keeping your setup organized, and maintaining a Fedora-based VeloxOS system.
---

:::note[Work in Progress]
VeloxOS is transitioning to a **Fedora** base. Exact repository names, tool defaults, and workflows are being refined as builds progress and will be updated continuously.
:::

Welcome to VeloxOS. As the distribution moves to a **Fedora** foundation, package management follows familiar Fedora conventions — paired with a clean, curated set of defaults and utilities rather than heavy custom abstractions.

This guide covers the essentials for installing software, organizing your notes or custom scripts, and keeping your system tidy.

---

## Installing & Managing Software

On a Fedora-based setup, standard system packages are managed with `dnf`, alongside Flatpaks or dedicated repositories where appropriate.

### 1. Installing Packages via `dnf`
To install standard packages from enabled repositories:

```bash
sudo dnf install <package-name>

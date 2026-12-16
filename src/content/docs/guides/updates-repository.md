---
title: Updates & Configuration Management
description: How to keep a Fedora-based VeloxOS setup updated and manage system changes cleanly.
---

:::note[Work in Progress]
VeloxOS is transitioning to a **Fedora** base. Specific defaults, repository details, and update notes will continue to be refined as builds evolve.
:::

As VeloxOS moves to a **Fedora** foundation, system updates and configuration management follow straightforward, predictable Fedora workflows rather than older NixOS Flake or generation models.

---

## System Updates

Keeping your system current on a Fedora-based setup is simple and can be handled directly from the terminal or through your desktop software tools.

### Updating via Terminal
To refresh package metadata and install available updates across your system:

```bash
sudo dnf upgrade --refresh
```

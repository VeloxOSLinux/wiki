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
:::tip[Check Before Rebooting]
Kernel and core system updates typically take effect after a reboot. If a large batch of system updates was applied, restarting cleanly ensures all updated services and modules are active.
:::

## Managing Configuration & Tweaks

Rather than scattering one-off commands or manual edits across random locations, keep your system notes, helper scripts, and custom application settings organized in a clean, versioned workspace.

* Keep notes and scripts structured: Store personal helper scripts, build notes, and custom configuration files in a dedicated directory in your home folder so they are easy to back up and track.
* Test changes deliberately: Apply configuration or package changes one step at a time so you can easily tell what affected behavior if something needs adjustment.
* Rely on clean baselines: A reliable Fedora base keeps day-to-day updates predictable without requiring constant low-level tinkering just to stay current.

:::note[Evolving Documentation]
Details around custom repositories, ISO build workflows, and specific desktop defaults will be added step by step as the Fedora-based VeloxOS foundation matures.
:::

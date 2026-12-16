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
```
For example, installing common desktop or gaming utilities:
```bash
sudo dnf install mangohud obs-studio
```
To remove a package you no longer need:
```bash
sudo dnf remove <package-name>
```

### 2. Searching & Updating
Keep your system packages current and search for available tools cleanly from the terminal:
```bash
sudo dnf upgrade
dnf search <keyword>
```

### 3. Keep Custom Tweaks Separate
Instead of scattering one-off commands or manual edits across random locations, keep your personal scripts, helper commands, and custom configuration notes in a dedicated folder in your home directory (for example `~/velox-notes` or `~/scripts`). That makes backups and migrations much easier later on.

## Organizing Your Setup

While VeloxOS is being rebuilt on Fedora, keeping your personal files and custom tweaks structured saves time whenever a new build or fresh test installation comes around:
```bash
~/velox-workspace/
├── scripts/        # Personal helper scripts & small automation snippets
├── configs/        # Application or desktop settings you want to back up
└── notes.md        # Build notes, tested packages, and personal reminders
```

## Keeping the System Clean

Fedora handles package updates and dependency cleanup cleanly out of the box, with only minimal maintenance needed from your side.
Removing Unused Dependencies

After removing packages or testing software over time, orphaned dependencies can sometimes remain:
```bash
sudo dnf autoremove
```
:::tip[Good Practice]
Before changing core system settings or testing experimental repositories, make a quick backup of your personal configs or take a filesystem snapshot if your setup uses one.
:::

---
title: Performance & Tuning
description: Practical notes on responsiveness, memory handling, and system tuning for a Fedora-based VeloxOS setup.
sidebar:
  order: 2
---

:::note[Work in Progress]
VeloxOS is transitioning to a **Fedora** base. Specific tuning defaults, kernel choices, and configuration paths are being refined as builds mature.
:::

VeloxOS aims for a responsive desktop and dependable day-to-day performance without unnecessary overhead. Rather than stacking experimental tweaks on top of each other, the focus is on a clean **Fedora** foundation and sensible, practical defaults.

---

## Responsiveness & Kernel Defaults

A solid base kernel and clean scheduling keep everyday desktop tasks and games feeling smooth without constant manual intervention.

* **Predictable baseline:** Fedora's standard kernel already provides a well-tested, up-to-date foundation for modern hardware, desktop sessions, and gaming workloads.
* **Focused adjustments:** Where specific tuning makes sense, changes should stay clear and reversible rather than introducing fragile edge cases.
* **Balanced trade-offs:** Responsiveness matters most when it does not come at the cost of stability or straightforward maintenance.

---

## Memory & zRAM

When physical memory fills up under heavy multitasking or demanding games, compressed swap in memory helps keep the system responsive compared to slow disk swap alone.

* **Faster recovery under pressure:** Compressing swapped pages in RAM avoids waiting on slower storage I/O during sudden memory spikes.
* **Less wear on storage:** Keeping temporary swap activity off your SSD or NVMe drive reduces unnecessary write cycles.
* **Practical sizing:** Choose zRAM size and swap settings to fit your actual RAM capacity and workload rather than relying on one-size-fits-all extremes.

---

## System & Gaming Tuning

Keep system-level adjustments deliberate and documented so you always know what is active on your machine.

* **Only change what you need:** Start with clean defaults first, and add specific `sysctl` adjustments, launch options, or performance tools only when a workload or game actually benefits from them.
* **Keep notes in one place:** Document any custom parameters or overrides in your own workspace notes so they are easy to reproduce or roll back later.
* **Verify after changes:** Test stability and behavior after adjusting system parameters so subtle issues are caught early.

:::tip[Practical Approach]
When experimenting with performance tweaks or gaming configurations, change one setting at a time and note what you changed — it makes troubleshooting far faster if something behaves unexpectedly.
:::

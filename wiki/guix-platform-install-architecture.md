---
type: concept
title: Universal GNU Guix Installer Architecture & Fail-Closed Verification
tags: [guix, linux, installer, hardware, verification, guile]
confidence: high
sources: [raw/2026-11-14-guix-platform-install-digest.md, raw/sources.md]
updated: 2026-11-14
---

# Universal GNU Guix Installer Architecture & Fail-Closed Verification

[guix-platform-install](https://github.com/theNewFolder/guix-platform-install) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)) generalizes GNU Guix installation across arbitrary `x86_64` and `aarch64` hardware while enforcing fail-closed verification gates.

## 1. From Platform Silos to Universal Hardware Probing (`GUIX_PLATFORM=generic`)

Hardcoded per-platform installers (`cloudzy`, `framework`, `framework-dual`) conflate four orthogonal axes: firmware interface (`UEFI` vs `BIOS`), storage bus naming, CPU architecture/vendor, and channel policy ([digest](../raw/2026-11-14-guix-platform-install-digest.md)):

- **Linux Partition Separator Rule (`NeedsPartitionSeparatorP`)**: In the Linux kernel (`block/partitions/core.c`), if a disk's base name ends with a digit (`nvme0n1`, `mmcblk0`, `loop0`, `md0`, `nbd0`), partition paths insert `p` (`/dev/nvme0n1p1`); alphabetic disk names (`sda`, `vda`, `xvda`) append the partition number directly (`/dev/sda1`) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Multi-Disk Blast-Radius Safety Gate (`SelectTargetDevice`)**: Workstations frequently hold multiple NVMe/SATA drives (`cold`/`work` storage). Relying on `/dev/nvme0n1` enumeration order is unsafe because PCIe probe order can flip across reboots ([digest](../raw/2026-11-14-guix-platform-install-digest.md)). `SelectTargetDevice` pins target disks by `TARGET_MODEL`, `TARGET_SERIAL`, and `WWN`, verifies `/sys/block/<disk>/holders` is empty (protecting active LVM/LUKS/RAID volumes), and forces an interactive `/dev/tty` selection if multiple disks are present ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Bootloader & Architecture Matrix**: Auto-detects `/sys/firmware/efi` (`grub-efi-bootloader` or `grub-efi-removable-bootloader` for `x86_64-efi` `grubx64.efi` and `arm64-efi` `grubaa64.efi`) versus Legacy BIOS (`grub-bootloader` with a 1 MiB unformatted `bios_grub` GPT partition) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Pure Libre Default (`linux-libre`) vs Explicit Opt-In (`USE_NONGUIX=yes`)**: The `generic` installer defaults to 100% FSF/GNU Free Software (`linux-libre`) and official GNU Guix substitutes, isolating non-free firmware and microcode behind an explicit `USE_NONGUIX=yes` opt-in layer ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).

## 2. Live ISO Store & Filesystem Invariants

- **RAM Overlay Protection**: Live ISO `/` lives on a small RAM overlay. Steps 2 and 4 sync `/gnu/store` to `/mnt/gnu/store`, start `herd start cow-store /mnt`, and redirect `TMPDIR=/mnt/var/tmp` and `XDG_CACHE_HOME=/mnt/var/cache` onto the target disk before building ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Swapfile Creation on `ext4`**: Uses `dd if=/dev/zero` rather than `fallocate` because `fallocate` creates unwritten extents (logical holes) that the Linux kernel `swapon(2)` syscall rejects on `ext4` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Guix Shebang & ASCII Rules**: Guix System has no `/bin/bash` (`/bin` contains only `/bin/sh`); scripts must use `#!/run/current-system/profile/bin/bash` or `#!/usr/bin/env bash`, and Guile scripts with multiple flags must use the backslash meta-switch (`#!/run/current-system/profile/bin/guile \` + `--no-auto-compile -s` + `!#`) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).

## 3. The Three Iron Laws of Fail-Closed Verification Gates

Analysis of seven historical false-green CI checks in `lib/validate-before-deploy.sh` yielded three verification laws ([digest](../raw/2026-11-14-guix-platform-install-digest.md)):
1. **Report the denominator**: Every check must print how many items it inspected (`28 files scanned`, `107 files verified`) so an empty glob cannot silently pass ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
2. **Gate on exit status, never substring grep**: Piping `go test ./... | grep -q "ok"` passes if *any* package prints `ok` while sibling packages fail ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
3. **A check that cannot run must fail**: Suppressing stderr (`grep -P ... 2>/dev/null`) turned an unsupported GNU flag on macOS BSD `grep` into a silent exit code `2` that was misread as "no Unicode found" ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).

See also [[guix-build-acceleration]], [[guile-scheme-gexp-shepherd-guide]], and [[cross-agent-knowledge-sync]].

# Digest: `guix-platform-install` Universal Hardware Architecture, Build Acceleration & Guile/Org Pedagogy (2026-11-14)

- **Repository**: https://github.com/theNewFolder/guix-platform-install
- **UpstreamGNU Guix Manual References**:
  - G-Expressions: https://guix.gnu.org/manual/en/html_node/G_002dExpressions.html
  - Shepherd Services: https://guix.gnu.org/manual/en/html_node/Shepherd-Services.html
  - Invoking `guix-daemon`: https://guix.gnu.org/manual/en/html_node/Invoking-guix_002ddaemon.html
  - Invoking `guix publish`: https://guix.gnu.org/manual/en/html_node/Invoking-guix-publish.html
  - Daemon Offload Setup: https://guix.gnu.org/manual/en/html_node/Daemon-Offload-Setup.html
  - Package Micro-Architecture Tuning (`--tune`): https://guix.gnu.org/en/blog/2023/package-tuning-for-specific-micro-architectures/

## Key Findings Distilled

1. **Universal Hardware Generalization (`GUIX_PLATFORM=generic`)**:
   - Replaces hardcoded per-platform silos (`cloudzy`, `framework`, `framework-dual`) with runtime probing of CPU architecture (`x86_64` / `aarch64`), CPU vendor (`GenuineIntel`, `AuthenticAMD`, `ARM`), firmware boot mode (`/sys/firmware/efi` UEFI vs Legacy BIOS `bios_grub`), and RAM/core counts.
   - Implements the Linux kernel `disk_name()` partition separator rule (`NeedsPartitionSeparatorP`): block devices ending in a digit (`nvme0n1`, `mmcblk0`, `loop0`, `md0`, `nbd0`) insert `p` before the partition number (`nvme0n1p1`), while alphabetic block devices (`sda`, `vda`, `xvda`) append the digit directly (`sda1`).
   - Enforces a **Multi-Disk Blast-Radius Safety Gate**: matches `TARGET_MODEL`, `TARGET_SERIAL`, and `WWN`, checks `/sys/block/<disk>/holders` for active LVM/LUKS/RAID holders, and prompts on `/dev/tty` when multiple disks exist so secondary data drives are never wiped.
   - Defaults to **100% Pure Libre GNU Guix (`linux-libre`)** while isolating non-free firmware/microcode behind an explicit opt-in flag (`USE_NONGUIX=yes`).

2. **7-Layer Guix Build & Substitute Acceleration**:
   - Layer 1: Deterministic channel lockfiles (`channels-pinned.scm`) verified with `guix weather` to stay behind the Cuirass build frontier (~100% substitute hit rate).
   - Layer 2: Multi-mirror substitute redundancy (`https://bordeaux.guix.gnu.org` + `https://ci.guix.gnu.org`) with `zstd` compression.
   - Layer 3: LAN peer substitute sharing via `guix publish --compression=zstd:3 --cache=/var/cache/guix/publish --advertise` and client `(discover? #t)` over Avahi mDNS.
   - Layer 4: GIPS (Guix IPFS Peer-to-Peer Substitute Mesh) over IPFS + GNUnet GNS for cross-WAN multi-machine substitute sharing.
   - Layer 5: Daemon parallelism (`--cores=0 --max-jobs=N`) sized to system RAM (~4 GiB per heavy job) plus `--gc-keep-derivations=yes` and `--gc-keep-outputs=yes`.
   - Layer 6: RAM-backed `tmpfs` `/tmp` on machines with >= 16 GiB RAM (and disk-backed `TMPDIR=/mnt/var/tmp` during live ISO installs to avoid RAM overlay exhaustion).
   - Layer 7: Distributed SSH builds via `guix offload` (`/etc/guix/machines.scm`) and selective leaf-package SIMD optimization via `--tune=native`.

3. **The Seven Gates That Passed By Not Looking (Verification Engineering)**:
   - Documents seven real false-green verification failure modes: unenforced shebang rules (`#!/bin/bash` fails on Guix because `/bin` only has `/bin/sh`), partial manifest hashing (1 of 54 files), silent `grep -P 2>/dev/null` crashes on BSD/macOS grep, `go test | grep -q "ok"` masking package failures, `set -e` aborting tolerated test loops, container-coupled device tests, and conflating Scheme evaluation with derivation building.

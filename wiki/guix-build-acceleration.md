---
type: concept
title: GNU Guix 7-Layer Build & Substitute Acceleration Stack
tags: [guix, performance, substitutes, build-speed, ipfs, daemon]
confidence: high
sources: [raw/2026-11-14-guix-platform-install-digest.md, raw/sources.md]
updated: 2026-11-14
---

# GNU Guix 7-Layer Build & Substitute Acceleration Stack

Accelerating GNU Guix (`guix system reconfigure`, `guix pull`, `guix shell`) relies on a 7-layer short-circuit hierarchy documented in [guix-platform-install](https://github.com/theNewFolder/guix-platform-install) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)):

1. **Layer 1 — Deterministic Channel Lockfiles (`channels-pinned.scm`, ~0 ms)**:
   - Unpinned `guix pull` often lands ahead of the Cuirass build frontier, triggering multi-hour local compilations of `linux-libre`, `gcc`, or `rust` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
   - Check coverage with `guix weather`, export known-good commits via `guix describe --format=channels > /etc/channels-pinned.scm`, and deploy with `guix time-machine -C /etc/channels-pinned.scm` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
2. **Layer 2 — Multi-Mirror Substitute Redundancy (`50–300 ms`)**:
   - Configure both official farms (`https://bordeaux.guix.gnu.org` first, then `https://ci.guix.gnu.org`) in [`guix-configuration`](https://guix.gnu.org/manual/en/html_node/Base-Services.html) so queue stalls on one farm transparently fail over to the other ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
3. **Layer 3 — LAN Peer Substitute Sharing (`guix publish` + mDNS `--discover`, `5–20 ms`)**:
   - Run [`guix publish`](https://guix.gnu.org/manual/en/html_node/Invoking-guix-publish.html) with `--compression=zstd:3 --cache=/var/cache/guix/publish --advertise` on a primary workstation and set `(discover? #t)` with `avahi-service-type` on LAN clients to share store items at LAN wire speed ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
4. **Layer 4 — GIPS (Guix IPFS P2P Substitute Mesh)**:
   - Uses content-addressed IPFS blocks + GNUnet GNS (`postinstall/recipes/add/gips.scm`) to share pre-built `.nar` archives across WAN nodes while preserving Guix's `/etc/guix/acl` OpenPGP `.narinfo` signature verification ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
5. **Layer 5 — `guix-daemon` Parallelism & GC Retention (`extra-options`)**:
   - Pass `--cores=0` and `--max-jobs=N` (sized at ~4 GiB RAM per concurrent job) alongside `--gc-keep-derivations=yes` and `--gc-keep-outputs=yes` to prevent garbage collection from evicting build plans and intermediate dependencies ([guix-daemon manual](https://guix.gnu.org/manual/en/html_node/Invoking-guix_002ddaemon.html), [digest](../raw/2026-11-14-guix-platform-install-digest.md)).
6. **Layer 6 — RAM-Backed Build Scratch (`tmpfs` `/tmp`)**:
   - Mounting `/tmp` on `tmpfs` (`mode=1777,size=50%`) on hosts with >= 16 GiB RAM eliminates SSD write amplification during source unpacking and compilation ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
7. **Layer 7 — Distributed [`guix offload`](https://guix.gnu.org/manual/en/html_node/Daemon-Offload-Setup.html) & Selective [`--tune=native`](https://guix.gnu.org/en/blog/2023/package-tuning-for-specific-micro-architectures/)**:
   - Offload heavy derivations over SSH (`/etc/guix/machines.scm` with `ControlMaster auto`), and apply `--tune=native` only to compute leaf packages (`ffmpeg`, `openblas`) rather than global `CFLAGS` that invalidate binary substitutes ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).

See also [[guix-platform-install-architecture]] and [[guile-scheme-gexp-shepherd-guide]].

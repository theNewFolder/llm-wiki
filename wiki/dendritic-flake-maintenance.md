---
type: concept
title: Maintaining a dendritic Nix flake
tags: [nix, flakes, nix-darwin, home-manager, verification]
confidence: high
updated: 2026-11-22
sources: [raw/2026-11-22-dendritic-flake-maintenance.md]
---

# Maintaining a dendritic Nix flake

Put each feature’s definitions in one module and expose the classes it needs through `flake.modules.<class>.<feature>`. A host composes the aspects it uses. For example, an SDK aspect can configure package licensing on Darwin and install the SDK through Home Manager. A module-specific package exception belongs with the feature that needs it. [flake-parts modules](https://flake.parts/options/flake-parts-modules.html)

Load feature modules from a predictable tree and keep helper expressions outside the automatic import set. A helper can be imported explicitly by two browser modules while each module owns the files for its own profile. Keep the import rules visible next to the flake entry point. [import-tree](https://github.com/denful/import-tree)

Refresh dependencies in an isolated checkout when the main tree has work in progress. Read the lock diff and review explicit source pins separately. Once decided, pin the validation commands with `--no-update-lock-file`. Treat `system.stateVersion` and `home.stateVersion` as compatibility settings. [Nix flake update](https://nix.dev/manual/nix/2.34/command-ref/new-cli/nix3-flake-update.html) · [nix-darwin](https://github.com/nix-darwin/nix-darwin) · [Home Manager](https://nix-community.github.io/home-manager/)

1. Evaluate and run flake checks with the candidate lock.
2. Build the exact host output and compare its closure with the active generation.
3. Activate the reviewed generation and verify the affected services, generated files, and client configuration in use.

Record the last verified state for each change. A closure comparison can identify additions and version changes even when activation is still pending. [nvd](https://gitlab.com/khumba/nvd) · [nix-darwin](https://github.com/nix-darwin/nix-darwin)

See [[flake-layout-shared-nixos-darwin]] for the class-first directory layout.

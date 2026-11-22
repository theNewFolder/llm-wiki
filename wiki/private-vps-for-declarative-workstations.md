---
type: concept
title: A private VPS for declarative workstations
tags: [nix, vps, ai-gateway, mcp, tailscale, secrets]
confidence: high
sources: [raw/2026-11-22-declarative-desktop-and-vps.md]
updated: 2026-11-22
---

# A private VPS for declarative workstations

1. Run Linux CI and scheduled reproducibility checks on a Linux VPS. Match its system and features to each derivation. Build Darwin outputs on a Darwin machine and upload selected results to a signed cache. Push from CI after a successful build or use an asynchronous queue so WAN failures leave the build path available. [Lix remote builds](https://docs.lix.systems/manual/lix/stable/advanced-topics/distributed-builds.html), [Lix post-build hooks](https://docs.lix.systems/manual/lix/stable/advanced-topics/post-build-hook.html), [Attic](https://github.com/zhaofengli/attic)
2. Pilot one AI client against a private gateway. Use a scoped, revocable virtual key with a budget and an explicit provider/model allowlist. Bind the service locally and restrict access with tailnet policy. Compare time to first token, request success, and spend against the client's direct route before adding clients. [Bifrost](https://docs.getbifrost.ai/overview), [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve)
3. Keep tools that need local files, Accessibility, or the logged-in desktop on the workstation. Scope unattended credentials to the remote workload. Keep interactive OAuth sessions on the original client and use supported provider authentication for the gateway. [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve), [1Password runtime injection](https://www.1password.dev/cli/secrets-environment-variables)

See [[dendritic-flake-maintenance]] and [[declarative-macos-desktop-integration]].

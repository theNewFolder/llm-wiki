---
type: entity
title: oms-MacBook-Pro (M5 Max workstation)
tags: [macos, nix-darwin, machine, live-state]
confidence: high
sources: [raw/2026-11-03-store-gc.md, raw/2026-10-17-live-machine-audit.md, raw/2026-10-16-m5-hybrid-contract.md, raw/2026-09-05-routing-memory-wiki-audit.md]
created: 2026-10-17
updated: 2026-11-03
---

# oms-MacBook-Pro — live state (2026-11-03)

Apple M5 Max, 128 GB unified memory, macOS 27.2 (26B123), user `om`, tz Asia/Dubai. Owned by the flake at `~/.config/nix-darwin` (flake-parts + nix-darwin + home-manager on Determinate Nix); `~/them5` is a script overlay — see [[hybrid-them5-overlay-contract]]. Supersedes the `gux`/`myosx` naming in [[nix-darwin-migration]] (never materialised; the real host is `oms-MacBook-Pro`).

| Layer | Live value |
|---|---|
| Nix | Determinate Nix 3.24.1 (Nix 2.35.3). No `nix.*` settings. VM Linux builder on. Automatic GC via determinateNixd. System profile keeps 5 generations. Do not `nix store optimise` on this APFS volume. |
| WM | OmniWM (AeroSpace removed 2026-10-10; yabai never installed here) — [[tiling-wm-macos]] |
| Shell/terminal | zsh via home-manager, Ghostty, starship, Tokyo Night palette (`vars.palette`) |
| Emacs | `emacs-plus-app` cask + nix-managed `~/.config/emacs` |
| Secrets | 1Password `op.env.tpl` + opnix — [[secrets-1password-op-run]] |
| AI CLIs | `claude` 2.1.300 (`~/.local/bin`), `codex` 0.163.0 (`/opt/homebrew/bin`, **not on PATH**), `agy` 1.3.5 (Antigravity, replaces Gemini CLI) — [[mcp-config-sync-three-clis]] |
| MCP registry | `modules/ai/mcp.nix` → `~/.config/mcp/servers.json` (18 servers as of 2026-11-03) |
| Skills | `~/.claude/skills/myosx-*` + 80 `offensive-*`; `~/.agents/skills` only has the nix `nix-darwin` link — [[agent-skills-locations-2026]] |
| Knowledge | `~/Documents/ObsidianVault` (434 pages, git, 230 dirty) — [[memory-stores-on-the-mac]]; `~/code/llm-wiki` clean clone of this repo |
| Local inference | Ollama (brew, launchd env from `ai.nix`), oMLX, llama-cpp — [[local-inference-m5]] |

## Store hygiene (measured 2026-11-03)

The Sunday 04:00 generation trim does not replay a slot missed while the Mac is off. That left 95 system generations (`system-1-link` still present) and a 121G store; the trim log was empty. Trimmed to generations 91–95, then `nix-store --gc` deleted 13307 paths and freed 19.3 GiB. Store `du` is 98G; the `/nix` volume went from 123Gi to 99Gi used. Generation 95 stayed the running system through the GC. The trim job was then changed to also run at load and to record its exit code. That switch activated generation 96 (closure 1625 paths, +152 bytes, launchd plist only). RunAtLoad immediately trimmed generation 91, leaving 92–96. Homebrew cleanup freed 680.7 MB of old cask downloads. The ~28G uv cache was left alone because live MCP servers have it open. `iogpu.wired_limit_mb` is 114688. Measurements: `raw/2026-11-03-store-gc.md`.

## Open defects (measured 2026-10-17, not re-tested 2026-11-03)
- `~/.gemini/settings.json` is dead: agy reads `~/.gemini/config/mcp_config.json` and `AGENTS.md`/`GEMINI.md`; fix belongs in `mcp-sync`.
- `codex` not on PATH (brew formula at `/opt/homebrew/bin`; shell PATH lacks it).
- `~/Documents/second-brain` does not exist; them5 `capture`, raycast capture, hermes scripts and `ai/wiki/*` point at it.
- Vault `AGENTS.md` cites stale `~/myox/modules/ai.nix` + `~/.config/mcp/mcp.json`.
- nix-darwin working tree has 29 uncommitted files on branch `hybrid-them5-overlay-2026-10-16`.
- them5 `ai/configs/CLAUDE.md`/`GEMINI.md` still describe yabai + `/Users/o/them5` + `just bootstrap`.

## Operating rules (from the live config)
`nh darwin switch` from Ghostty (App Management permission); `git add -N` new files before `nix eval`; `nix eval --raw .#darwinConfigurations.oms-MacBook-Pro.system.drvPath` before building; rollback `sudo darwin-rebuild switch --rollback`; after macOS update `sudo xcodebuild -license accept`.

Source pages: [[live-machine-audit-2026-10-17]], [[m5-hybrid-contract-2026-10-16]], [[routing-memory-wiki-audit-2026-09-05]].

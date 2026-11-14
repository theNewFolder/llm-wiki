---
type: concept
title: Guile Scheme, G-Expressions, Shepherd PID 1 & Org-Babel Literate Systems
tags: [guile, scheme, lisp, gexp, shepherd, emacs, org-mode]
confidence: high
sources: [raw/2026-11-14-guix-platform-install-digest.md, raw/sources.md]
updated: 2026-11-14
---

# Guile Scheme, G-Expressions, Shepherd PID 1 & Org-Babel Literate Systems

Synthesizes the core mental models from the 6-module textbook in [guix-platform-install](https://github.com/theNewFolder/guix-platform-install) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)):

## 1. Two-Stage Metaprogramming: Quote vs [G-Expressions](https://guix.gnu.org/manual/en/html_node/G_002dExpressions.html)

| Operator | Scheme Syntax | G-Expression Syntax | Stage Boundary Crossed |
|---|---|---|---|
| **Quote** | `'expr` or `` `expr `` | `#~expr` (`gexp`) | Serializes code for the `/gnu/store` builder or Shepherd PID 1 ([G-Expressions manual](https://guix.gnu.org/manual/en/html_node/G_002dExpressions.html)) |
| **Unquote** | `,val` | `#$val` (`ungexp`) | Lowers a host `<package>` or `<file-like>` object into its `/gnu/store/<hash>-...` path and registers it in `.drv` `InputDrvs` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)) |
| **Unquote-Splicing** | `,@list` | `#$@list` (`ungexp-splice`) | Splices a host list of packages/arguments into the staged builder expression ([digest](../raw/2026-11-14-guix-platform-install-digest.md)) |

## 2. Linux Boot to [GNU Shepherd](https://guix.gnu.org/manual/en/html_node/Shepherd-Services.html) PID 1

1. **Firmware (`UEFI` / `BIOS`) → GNU GRUB**: Every system generation is an immutable menu entry pointing into `/gnu/store/...-linux-libre` and `/gnu/store/...-raw-initrd` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
2. **Guile RAM `initrd`**: PID 1 inside the initrd is a compiled Guile G-expression that loads kernel modules (`initrd-modules`), unlocks LUKS2 (`mapped-devices`), mounts `/` and `/gnu/store`, and executes `pivot_root` ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
3. **Activation & Shepherd PID 1**: The system's `boot` script populates `/etc` and `/run/current-system` symlinks, then starts `shepherd` as PID 1, where services compose via a directed acyclic graph of `service-extension` edges ([Shepherd manual](https://guix.gnu.org/manual/en/html_node/Shepherd-Services.html), [digest](../raw/2026-11-14-guix-platform-install-digest.md)).

## 3. Emacs Lisp vs Guile Scheme & Byte-Exact Org Tangling

- **Elisp vs Guile Scheme**: Elisp is a Lisp-2 (`#'fn` and `funcall`) where `'()` and `nil` are falsy; Guile Scheme is a Lisp-1 with mandatory tail-call optimization (TCO) where `#f` is the *only* falsy value (`'()` and `0` are `#t`) ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).
- **Byte-Exact Org Tangling**: Standard `org-babel-tangle` trims leading/trailing blank lines, which can corrupt unified diff patches; parsing `src-block` AST nodes via `org-element-map` writes `:tangle` targets verbatim ([digest](../raw/2026-11-14-guix-platform-install-digest.md)).

See also [[guix-platform-install-architecture]] and [[guix-build-acceleration]].

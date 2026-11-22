# Sources for declarative macOS desktop and VPS integration

- [yabai manual](https://github.com/asmvik/yabai/blob/b4bfb51f/doc/yabai.asciidoc) and [yabai focus configuration](https://github.com/asmvik/yabai/wiki/Configuration/afb4046ca45b4da4750522f3810d4d1ed009e5aa) document selective query fields and separate focus and pointer settings.
- [Hammerspoon chooser](https://www.hammerspoon.org/docs/hs.chooser.html), [background tasks](https://www.hammerspoon.org/docs/hs.task.html), and [URL events](https://www.hammerspoon.org/docs/hs.urlevent.html) describe choosing from a snapshot and invoking the same action from another app.
- [Raycast hotkeys and aliases](https://manual.raycast.com/command-aliases-and-hotkeys) documents the root launch URL. [Script Commands](https://manual.raycast.com/script-commands) documents command discovery from a registered directory.
- [SketchyBar](https://github.com/FelixKratz/SketchyBar), [nix-darwin options](https://nix-darwin.github.io/nix-darwin/manual/), and [Apple Finder view options](https://support.apple.com/guide/mac-help/change-view-options-in-the-finder-on-mac-mchldaafb302/mac) cover events, declarative defaults, and folder-level view choices.
- [Zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html) documents ZLE availability in a terminal. [fzf-tab](https://github.com/Aloxaf/fzf-tab) documents where to load the plugin.
- [KeyCastr v0.11.1 visualizer](https://github.com/keycastr/keycastr/blob/v0.11.1/keycastr/KCDefaultVisualizer.m) and [KeyCastr permissions](https://github.com/keycastr/keycastr/tree/v0.11.1#enabling-accessibility-api) document shortcut filtering and the macOS permission gate.
- [Lix remote builds](https://docs.lix.systems/manual/lix/stable/advanced-topics/distributed-builds.html), [Lix post-build hooks](https://docs.lix.systems/manual/lix/stable/advanced-topics/post-build-hook.html), and [Attic](https://github.com/zhaofengli/attic) document platform matching, upload latency, and a self-hosted binary cache.
- [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve), [Bifrost](https://docs.getbifrost.ai/overview), and [1Password runtime injection](https://www.1password.dev/cli/secrets-environment-variables) document private access, scoped gateway keys, and command-scoped provider credentials.

## Local measurements

On one Apple Silicon Mac, each scenario used four warmups and 20 measured Zsh startups. Mean without a TTY went from 38.6 to 36.9 ms after gating fzf-tab on ZLE. Mean under a PTY was 40.9 and 40.8 ms. The PTY difference was within sample variation.

A read-only 20-sample yabai query gave a 5.08 ms median for the switcher's selected fields and 10.02 ms for the unrestricted query. Keeping titles had negligible cost in that sample. These timings cover the query itself. Window selection, Finder rendering, and terminal graphics require their own measurements.

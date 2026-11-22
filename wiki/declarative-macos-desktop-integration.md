---
type: concept
title: Declarative macOS desktop integration
tags: [macos, nix-darwin, hammerspoon, yabai, raycast, performance]
confidence: high
sources: [raw/2026-11-22-declarative-desktop-and-vps.md]
updated: 2026-11-22
---

# Declarative macOS desktop integration

Give yabai ownership of focus and space geometry, SketchyBar ownership of status, and Hammerspoon ownership of user-triggered launch and switch actions. Reserve exactly the bar height in yabai. Use one shared palette and keep status updates driven by events wherever the bar already provides them. [yabai manual](https://github.com/asmvik/yabai/blob/b4bfb51f/doc/yabai.asciidoc), [SketchyBar](https://github.com/FelixKratz/SketchyBar)

Have Raycast Script Commands call the same Hammerspoon URL handler as the keyboard shortcut. Query only the needed yabai fields on invocation and run the process asynchronously. Use the window ID as the selection identity, exclude hidden and minimized windows if the action only supports available windows, and handle a failed focus when the snapshot has gone stale. Set a foreground color explicitly on styled text in dark choosers. [Hammerspoon chooser](https://www.hammerspoon.org/docs/hs.chooser.html), [Hammerspoon tasks](https://www.hammerspoon.org/docs/hs.task.html), [Raycast Script Commands](https://manual.raycast.com/script-commands)

Set Finder's default view and sidebar sizing through nix-darwin. Finder can remember a different view per folder. KeyCastr supports modified-key filtering and still needs the macOS permission for input capture. [nix-darwin options](https://nix-darwin.github.io/nix-darwin/manual/), [Apple Finder view options](https://support.apple.com/guide/mac-help/change-view-options-in-the-finder-on-mac-mchldaafb302/mac), [KeyCastr](https://github.com/keycastr/keycastr/tree/v0.11.1#enabling-accessibility-api)

Benchmark shell startup with and without a PTY. Gate line-editor plugins on ZLE and preserve plugin load order in an interactive terminal. On one setup this changed mean non-TTY startup from 38.6 to 36.9 ms, with no detectable PTY difference. [Zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html), [measurement notes](../raw/2026-11-22-declarative-desktop-and-vps.md)

See [[dendritic-flake-maintenance]] and [[private-vps-for-declarative-workstations]].

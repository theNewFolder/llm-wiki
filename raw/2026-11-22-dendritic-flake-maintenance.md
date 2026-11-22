# Source notes for dendritic flake maintenance

- The [flake-parts module registry](https://flake.parts/options/flake-parts-modules.html) exposes `flake.modules.<class>.<feature>`. The outer key specifies the module class.
- [import-tree](https://github.com/denful/import-tree) supplies a directory import function. Keep data and helpers outside its import set.
- The [Nix flake update manual](https://nix.dev/manual/nix/2.34/command-ref/new-cli/nix3-flake-update.html) explains full and input-specific lock refreshes. An explicit source revision or release tag still constrains the update.
- [nix-darwin](https://github.com/nix-darwin/nix-darwin) documents host configuration and activation. [Home Manager](https://nix-community.github.io/home-manager/) documents per-user configuration and state-version options.
- [nvd](https://gitlab.com/khumba/nvd) compares Nix closures. A version diff and a runtime check answer different questions.

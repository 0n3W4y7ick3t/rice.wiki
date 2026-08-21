Machines are told apart by **yadm class, never hostname**. Each machine sets
its class once (`yadm config local.class desktop`) and `yadm alt` materializes
the per-class files: a tracked `file##class.desktop` becomes the deployed
symlink `file`. The laptop's hostname is `archtop` but its class is `x13` on
purpose, as a standing reminder that the two are unrelated.

## Alternates currently in the tree

| deployed file | alternates |
|---|---|
| `.config/hypr/machine.lua` | `##class.desktop`, `##class.x13`, `##default` |
| `.config/hypr/machine.conf` | same three (hyprlang rollback, see [[Hyprland]]) |
| `.config/waybar/config.jsonc` | `##class.x13`, `##default` |
| `.config/shell/statusbar.local.example` | `##class.x13`, `##default` — the *seed* for an untracked seam is itself per-class (see [[Seams]]) |
| `.zshrc` | `##class.server` |
| `.config/nvim/init.vim` | `##class.server` |
| `.config/nvim/colors/jellybeans.vim` | `##class.server` |

The `wsl` class exists in the README's deploy instructions but has no
alternates yet; a wsl machine just gets the defaults.

## Rules that bite

- **Edit the `##class.*` file, never the symlink**, and never copy a repo
  class-default over a deployed symlink.
- **`yadm alt` only links tracked files.** A brand-new alternate does nothing
  until it's been `yadm add`ed; run alt again after the add. Learned during
  the Lua migration when `machine.lua` refused to appear.
- Anything true of only one machine (monitors, GPU env, input quirks,
  distro-specific autostarts and plugins) goes in the machine alternate.
  Shared files may not assume a distro; that rule was enforced the hard way
  when two Gentoo-only lines in the shared Hyprland config broke the Arch
  laptop.

## Adding a machine

1. Deploy per [[Bootstrap and Sync]].
2. `yadm config local.class <class>` — reuse a class if the machine is a
   sibling, otherwise pick a new name.
3. New class: create the `##class.<name>` alternates that need to differ
   (start with `.config/hypr/machine.lua##class.<name>`), `yadm add` them,
   commit, then `yadm alt` on the machine.
4. Verify: `ls -l ~/.config/hypr/machine.lua` points at the right alternate,
   `hyprctl configerrors` is empty.

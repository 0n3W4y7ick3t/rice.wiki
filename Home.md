> **Personal notes.** This wiki is my own operational reference for my own
> machines. Nothing here is a guide, nothing is supported, and plenty of it
> only makes sense on my hardware. Borrow ideas freely, expect nothing to
> work unmodified.

This repo is the **user layer** of my fleet: everything that lives in `$HOME`,
deployed with [yadm](https://yadm.io). The split with the sibling repo
[deployLinux](https://github.com/0n3W4y7ick3t/deployLinux) is one line: if it
needs root it belongs there; if it lives in `$HOME` it belongs here. That
repo has its own [wiki](https://github.com/0n3W4y7ick3t/deployLinux/wiki).

## Machines

| hostname | yadm class | distro / init | role |
|---|---|---|---|
| neverland | `desktop` | Gentoo + OpenRC | desktop, two 4K panels, RTX 5080 |
| archtop | `x13` | Arch + systemd | ThinkPad X13 Gen 4 |
| — | `wsl` | WSL2 Arch | shell-only |
| — | `server` | any | headless |

Hostname and class are deliberately unrelated; everything keys off the class.
See [[Machines and Classes]].

## Pages

- [[Machines and Classes]] — the yadm class/alternate model and the add-a-machine runbook
- [[Hyprland]] — Lua config layout, session restore, keybindings pipeline, the 0.57 migration
- [[Scripts]] — what everything in `.scripts/` does, one line each
- [[Seams]] — the untracked files the tracked ones depend on, and how they get seeded
- [[Bootstrap and Sync]] — deploy flow, the yadm hooks, where commits happen
- [[Gotchas]] — hard-won, expensively learned

Each of these cost real debugging time. The system-layer counterparts live in
the [deployLinux wiki](https://github.com/0n3W4y7ick3t/deployLinux/wiki).

## AQ_DRM_DEVICES is a colon-separated list

The stable `/dev/dri/by-path/…` node names contain colons
(`pci-0000:01:00.0-card`), so putting one in that variable makes aquamarine
split it into garbage, find zero GPUs and abort — that was the 2026-08-12
"Hyprland won't start" with four identical crash reports. And `/dev/dri/cardN`
isn't stable across boots either. The pin therefore lives **only** in
`.config/shell/profile`, which resolves the by-path link to the real `cardN`
at login (fail-soft: node missing → variable unset → aquamarine probes
everything). Never set it in a Hyprland config or in the system layer.

## misc.disable_autoreload is load-bearing

Any yadm write unlinks the `machine.lua` symlink for an instant. Hyprland's
config watcher would fire inside that gap, fail the `require("machine")`, and
drop every monitor rule to the generic one — scale and rotation visibly wrong
until something reloads. No hook can win that race (`post_pull` runs before
yadm's internal alt), so the watcher is off and reloads are explicit only:
`$mod+F5` and the yadm hooks, which run alt first.

## fcitx5 on Wayland: XMODIFIERS only

The profile exports `XMODIFIERS`; forcing `GTK_IM_MODULE`/`QT_IM_MODULE`
pushes GTK4/Qt6 onto the X11 path and breaks the candidate popup. The system
layer deliberately does not set this variable anywhere — this repo owns it.

## Where the logs are when a start fails

- `~/.cache/hyprland/session.log` — start-hyprland stdout/stderr, rotated to
  `.old` on each login by the profile; without that redirect a backend
  failure vanishes with the tty scrollback.
- `~/.cache/hyprland/hyprlandCrashReport*.txt` — Hyprland's own reporter.
- `$XDG_RUNTIME_DIR/hypr/<sig>/hyprland.log` is tmpfs, gone after reboot.

Note that processes started via `hl.exec_cmd` have detached stdio, so their
output does not land in session.log the way exec-once output used to.

## The snapshot-overwrite lesson

hypr-session's daemon re-saves every 60 seconds. If restore fails silently,
the daemon overwrites the good snapshot with the current (empty) session
before anyone notices — which is exactly how the first Lua-manager login lost
a saved session (see [[Hyprland]] for the hyprctl semantics that caused it).
Restore aborts when the session already looks populated, and dispatch
failures are logged now, but the shape of the trap is worth remembering:
**a periodic writer downstream of a silent failure destroys the evidence.**

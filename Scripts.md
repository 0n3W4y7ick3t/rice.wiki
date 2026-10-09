One line per script, taken from their own headers. Ancestry is Luke Smith's
voidrice, ported to Wayland.

## Compositor glue (hypr-*)

- `hypr-gaps` — runtime gap control mirroring dwm togglegaps/defaultgaps/incrgaps; state in `/tmp/hyprgaps`.
- `hypr-layout` — switch layouts like the old dwm binds; publishes the dwm glyph to `/tmp/hyprlayout` for waybar.
- `hypr-windows` — menu of every open window, keyed on address because titles aren't unique.
- `hypr-quit` — really quit the focused app (SIGTERM the process); tray apps just hide from `killactive`.
- `hypr-session` — save/restore/daemon for window sessions; see [[Hyprland]].
- `hypr-keybindings-doc`, `keybindings-pdf` — generate the keybindings doc/PDF; see [[Hyprland]].
- `barsig` — poke a waybar custom module by the old dwmblocks signal number; never fails when waybar is absent.

## Day/night theme

`gammastep-start` runs gammastep in `-m dummy` as a pure solar clock: on this
NVIDIA box the gamma path can't tint (the `wlr-gamma-control` protocol reports
zero outputs), so gammastep only tells day from night. Its period hook flips
the GTK/portal light-dark scheme and drives `hyprsunset` over CTM — the path
that does work here — for the actual screen warmth at night (4000K). The hook
restarts `xdg-desktop-portal-gtk` so the GTK3 file chooser picks up the new
theme, and wakes it again before touching the gsettings key: that daemon is
D-Bus activated on demand, and Chrome and Slack only hear the flip through the
`SettingChanged` it emits, so a dead backend means a flip nobody sees. The
launcher asserts the current period at login and every 15 min (`--apply`
re-runs that logic standalone, and `post_pull` calls it after a pull),
waiting briefly for hyprsunset's socket so a night login is dark *and* warm at
once. Output goes to `~/.cache/gammastep.log`, rotated per login; neither
daemon is respawned, because a dead tint never breaks the theme.

## Menus (wmenu*)

The `wmenu` script shadows the real binary: it applies the Tokyo Night
palette and bar font, accepts dmenu spellings, drops X-only flags. On top of
it: `wmenuapps` (launcher: `bm-progs` favorites pinned, then PATH by launch
frequency), `wmenubluetooth` (bluetoothctl, the one interface Gentoo and Arch
share), `wmenubooks` (zathura history), `wmenuhandler` (choose opener for a
link), `wmenumount` / `wmenuumount` (partitions and MTP; `/`, `/boot`,
`/home` excluded from umount), `wmenumountcifs` (NAS shares via Avahi),
`wmenupass` (the `SUDO_ASKPASS` prompt, whole bar red so it can't be missed),
`wmenurecord` (screencast/video/audio), `wmenuscreenshots` (screenshots +
clipboard image history), `wmenuunicode` (emoji picker), `wmenuvm` (libvirt
start/shutdown/destroy), `prompt` (generic yes/no), `passmenu` (pass(1)
picker, `--type` types via wtype), `sysact` (leave/reboot/shutdown, each
snapshotting the session first).

## Clipboard and screenshots

- `clippick` — cliphist text history, re-copy and paste into the previously focused window.
- `clippick-img` — cliphist image history in fzf with live kitty-graphics preview.
- `clip`, `copy2clipboard` — pipe or file to clipboard, MIME-aware.
- `screenshot` — grim/slurp: full | region | window | region-edit; remembers the last path.

## Status bar (statusbar/sb-*)

dwmblocks-style modules for waybar: battery, clock, cpu, cpubars, memory,
nettraf, volume, moonphase, mailbox, forecast (from the cached wttr report),
fcitx5 (input-method flag) and playbacks (mpc/playerctl), the last two with
`-watcher` companions that poke `barsig` on events instead of polling. Price
tickers: `sb-crypto` (CoinGecko, batched) and `sb-stocks` (Yahoo spark),
click-to-expand with move notifications; which symbols sit on the bar is a
per-machine knob in the `statusbar.local` seam (see [[Seams]]). Their token
logos come from a purpose-built glyph font maintained by `build-logo-font`
(also feeds the wmenuunicode picker rows).

## Media and documents

`playback-control` (toggle/next/prev across mpd and playerctl),
`pauseallmpv`, `nvim-compiler` / `nvim-compiler-red` / `texclear` / `opout`
(compile documents from vim and open the output), `open` / `linkhandler`
(MIME/URL dispatchers), `booksplit`, `slider`, `noisereduce`, `sound-rip`,
`rotdir`, `tag`, `getbib`, `imgur`, `setbg` / `ranbg` (wallpaper, with pywal
hooks).

## System and misc

`shortcuts` (turn `bm-*` into aliases, zsh named dirs, lf and nvim maps — see
[[Seams]]), `snippets-type`, `getkeys`, `otp`, `passdrill` (daily passphrase
rehearsal nudge), `chrome-proxy`, `gh` (account router, see [[Seams]]),
`git-redate`, `blog-post`, `rssadd`, `forecast`, `ifinstalled`, `pyenv`,
`samedir`, `timer`, `blurlock` (pause all media, then lock), `steam` (shim
for the flatpak so wmenuapps sees it), `clean`, `firefox-clean`, `ext`,
`fastcomp`, `archlogo`, `unix`.

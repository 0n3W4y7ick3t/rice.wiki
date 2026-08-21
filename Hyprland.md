The compositor config is dwm's spiritual successor: the binds mirror the old
dwm `config.h`, and the retired dwm/st behavior lives on through
`hypr-layout`, `hypr-gaps` and `barsig` (see [[Scripts]]).

## Config layout (Lua since 2026-08-21)

Migrated ahead of Hyprland 0.57, which drops hyprlang support entirely.

- `hyprland.lua` — everything shared between machines.
- `machine.lua##class.*` — monitors, GPU env, input quirks, plugins; deployed
  as the `machine.lua` symlink by yadm alt (see [[Machines and Classes]]).
- `MOD` is a **global** defined above `require("machine")`, because require
  shares globals but not locals; a `local` in hyprland.lua would be nil inside
  machine.lua and its binds would silently never fire. Same ordering rule the
  hyprlang config had for `$mod` above `source =`.
- Binds are written one `hl.bind(...)` per line, no loops, because the
  keybindings doc generator and its CI diff are line-based.
- The old `hyprland.conf` + `machine.conf##*` stay tracked as the rollback:
  on 0.56.x, deleting `hyprland.lua` falls back to them. Remove them in a
  follow-up commit once 0.57 is deployed and verified on both machines.
- The format is chosen at **compositor startup** — `hyprctl reload` cannot
  hot-switch between hyprlang and Lua.

## hyprctl changed under the Lua manager

Once the config is a Lua root, hyprctl itself behaves differently. Every
script in this repo was re-ported for this on 2026-08-21:

- `hyprctl dispatch X` evaluates X **as Lua** (`hl.dsp.exec_cmd("kitty")`);
  the classic form errors.
- `hyprctl keyword` is gone — runtime overrides go through
  `hyprctl eval 'hl.config({ ... })'`.
- `hyprctl -j getoption` renamed the css-gaps field `.custom` → `.css`.
- `hyprctl eval` works (it refuses on a hyprlang root) but prints only
  ok/error, never return values.
- Plugin Lua functions (`hl.plugin.hyprexpo.expo("toggle")`) **act
  immediately** when called; they are not dispatcher constructors, so never
  wrap them in `hl.dispatch()`.

The lesson that paid for this list: on the first post-migration login,
hypr-session restore's classic dispatches all failed silently and the 60 s
daemon then overwrote the good session snapshot with the empty one.

## Session restore

`.scripts/hypr-session` (vendored from hypr-session-restore, MIT) snapshots
mapped windows and relaunches them from `/proc/<pid>/cmdline` on login.
`sysact` saves right before leave/reboot/shutdown; `exec-once` restores on
login and a daemon re-saves every 60 s so a power-button shutdown is at most
a minute stale. State: `~/.local/state/hypr-session/session.json`. Kill
switch: `touch ~/.local/state/hypr-session/disabled`. Its `dispatch()` logs
failures to stderr instead of swallowing them, for the reason above. One
caveat: processes spawned via `hl.exec_cmd` have detached stdio, so those
logs don't reach `session.log`.

## Keybindings doc pipeline

`.scripts/hypr-keybindings-doc` parses the `hl.bind(` lines of
`hyprland.lua` plus every `machine.lua##class.*` alternate (never the
deployed symlink, so output is machine-independent) into
`.local/share/KEYBINDINGS.md`, and with `--pdf` a typst-rendered PDF that
`$mod+F1` opens. Standalone `-- Section` comments become headings; a trailing
`-- desc` becomes the row's description. Freshness is enforced twice: the
yadm `pre_commit` hook regenerates and refuses to commit stale, and the
keybindings CI re-checks on push. The doc lives in `.local/share`, not
`.config/hypr`, so regenerating it can't retrigger its own CI.

## hyprexpo (both machines since 2026-08-21)

The plugin is the sandwichfarm fork on both machines; only the delivery
differs. The guarded bind (`MOD+SHIFT+0`) and the plugin settings live in
the shared `hyprland.lua`; `machine.lua` carries just the loading:

- **desktop**: portage package, loaded via `hl.plugin.load` with the
  `/usr/lib/hyprland-plugins` path. **Re-emerge after every Hyprland bump.**
- **x13**: built from source by hyprpm against Arch's hyprland headers
  (cmake/meson are in deployLinux's package list for exactly this); loaded
  by a `hyprpm reload -n` autostart. **`hyprpm update` after every Hyprland
  upgrade.**

Fork specifics: it registers `gaps_in/gaps_out`, not upstream's `gap_size` —
hyprlang silently ignored the stale key for months, the Lua manager rejects
it. The bind guards at press time (`if hl.plugin.hyprexpo then ...`) so a
missing plugin is a dead key, not an error, and the plugin config block is
guarded the same way because plugin config keys only exist after the .so
loads (the config is re-evaluated on plugin load).

## Upgrading Hyprland

Routine patch bump, either machine:

1. Rebuild the plugin — it's ABI-locked to the exact Hyprland build.
   Desktop: re-emerge the hyprexpo package. Laptop: `hyprpm update`.
   Forgetting is graceful: the load fails with a notification and
   `MOD+SHIFT+0` is a dead key until the rebuild, nothing else breaks.
2. Restart Hyprland (sysact leave → login; hypr-session restores windows).
3. `hyprctl configerrors` after the first login.

Minor version jump (0.5x), extras on top:

- Skim the release notes first — every 0.5x minor has broken something
  (window rules 0.53, colors 0.55, the config format itself in 0.57).
- Check the hyprexpo fork has a pin for the new Hyprland before upgrading;
  if it lags, the overview is a dead key until it catches up.
- The lua manager once changed `hyprctl` semantics underneath the scripts
  (see above), so press a few binds and run `hypr-gaps toggle` once after
  the first login.
- 0.57 specifically: the config side is already done (this page is the
  migration); once 0.57 is verified on both machines, delete the
  `hyprland.conf` + `machine.conf##*` rollback files in a follow-up commit.

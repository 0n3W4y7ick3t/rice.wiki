## Deploying

The system layer ([deployLinux](https://github.com/0n3W4y7ick3t/deployLinux))
ends its bootstrap by printing, never running, the handoff:

```sh
yadm clone https://github.com/0n3W4y7ick3t/rice.git
yadm config local.class desktop   # or x13 / wsl / server
yadm alt
yadm bootstrap
```

Ordering note: **mise must be installed before `yadm bootstrap`** — the nvim
setup needs the tree-sitter CLI and a python venv.

## The hooks

- **`post_pull`** — seeds the untracked seams from their templates (see
  [[Seams]]), re-applies the sparse-checkout rule that keeps `README.md` and
  `LICENSE` out of the worktree (tracked for GitHub, never materialized in
  `$HOME`), then forces `yadm alt` and reloads Hyprland. Alt is forced
  *before* the reload because yadm's own alt runs after hooks — reloading
  first would race the machine.lua symlink being recreated.
- **`post_alt`** — reloads Hyprland, because alt rewrites the machine.lua
  symlink and reloads are explicit-only (see the autoreload entry in
  [[Gotchas]]).
- **`pre_commit`** — if hypr config or the generator is staged, regenerates
  `KEYBINDINGS.md` and exits non-zero when the doc changed rather than
  silently staging it; review and `yadm add` it yourself. CI double-checks
  the same thing after push.

## Where commits happen

**yadm on a deployed machine is the commit location**, not a clone. Edit the
real file in `$HOME`, then `yadm add` / `yadm commit` / `yadm push`. A
`~/akira/rice` checkout, if one exists, is a reference copy only — committing
there produces a second history that nothing deploys from. The other
machines are pure consumers: `yadm pull`, and if an alternate changed,
`yadm alt` (the hooks handle both).

Commits are lowercase and scoped, no trailers. Since sparse-checkout hides
README.md from the worktree, editing it goes through git plumbing
(`yadm show HEAD:README.md`, edit, `yadm hash-object -w` +
`yadm update-index`) or the reference clone, whichever hurts less that day.

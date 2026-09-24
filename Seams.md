This repo is public, so nothing in it may say anything about who I work for
or what I work on: no employer names, no account names, no project names, no
directory bookmarks pointing at work trees. The way that rule stays livable
is the **seam pattern**: tracked files source or read untracked ones, and the
untracked ones hold everything machine-local or identity-shaped. `.gitignore`
keeps even its own patterns generic for the same reason.

## The seams

| untracked file | read by | seeded by |
|---|---|---|
| `~/.config/shell/profile.local` (chmod 600) | `shell/profile` at login | `post_pull` hook, from `profile.local.template` |
| `~/.config/shell/bm-dirs`, `bm-files`, `bm-progs` | `shortcuts`, `wmenuapps`, lf, nvim | `post_pull` + `bootstrap`, from the tracked `bm-*.example` |
| `~/.config/shell/statusbar.local` | the `sb-*` statusbar scripts (per-machine knobs: bar tickers, compact clock) | `post_pull` + `bootstrap`, from `statusbar.local.example` — which is itself a class alternate, so the x13 seed starts compact |
| `~/.config/gh/dirmap` | the `.scripts/gh` wrapper | by hand |
| `~/.gitconfig-*` | `.gitconfig` include chain | by hand |
| `~/.zshrc.local` | `.zshrc`, interactive shells only | by hand |

Rules of thumb:

- **Secret env vars go in `profile.local`**, not `.zshrc.local` — the login
  profile is sourced before the compositor starts, so the whole graphical
  session inherits them; `.zshrc.local` is interactive-shells-only and too
  late for compositor-launched apps.
- **Bookmark defaults change in the `.example` files**, never in the live
  ones — the live files are per-machine and free to drift.
- **The gh wrapper** maps directory prefixes to GitHub accounts through
  dirmap (tab-separated, first match wins) so `gh auth switch` is never
  needed. It only routes gh CLI commands; git's own credential calls are
  pinned per-directory inside the untracked gitconfig include chain.
- The version managers themselves (mise, rustup) and what they install are
  untracked, but `.config/mise/config.toml` is tracked: it is the fleet-wide
  tool set, toolchains plus the interactive dev CLIs. A per-project pin
  belongs in that repo's own `mise.toml`, never here.

## New machine, by hand

After [[Bootstrap and Sync]] has seeded what it can, recreate manually:
`gh/dirmap`, the `.gitconfig-*` include chain, real values in
`profile.local`, and personal entries in the `bm-*` files.

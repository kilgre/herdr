# Plan: "last tab" plugin

## Problem

Want a tmux-style `prefix+l` ("last window") equivalent: toggle back to the
previously-focused **tab** within the current workspace. Tabs only — no pane
involvement, no cross-workspace jumps.

## Why not the native `last_pane` key or a pane-level plugin

- Native `keys.last_pane` (currently bound to `prefix+l`) toggles the last
  *pane*, and does so globally across workspaces by design (its own default
  config comment says "global back-and-forth") — there's no config option to
  scope it, and no way for a plugin to intercept/veto a native action before
  it fires.
- A pane-level replacement plugin was investigated and is NOT straightforward:
  `herdr pane focus` only supports directional/neighbor focus
  (`--direction left|right|up|down`, always required) and `herdr agent focus
  <target>` only works for panes running a recognized agent — neither can
  jump to an arbitrary specific pane by ID. A working version would need
  geometry-based pathfinding via `herdr pane layout`, which is real
  engineering effort for a feature that isn't actually what's wanted here.
- Conclusion: drop the pane angle entirely. Tabs don't have this problem.

## Why "last tab" IS straightforward

Confirmed via CLI:

```
$ herdr tab focus --help
Usage: herdr tab focus <tab_id>
```

`tab focus <tab_id>` takes an **arbitrary tab ID directly** — same shape as
`herdr workspace focus <id>`, which is exactly what the already-installed
`third774.last-workspace` plugin uses. No pathfinding, no directional
restriction.

Event payloads (from `herdr api schema --json`) are minimal and sufficient:

```
tab_focused: { type, tab_id, workspace_id }
tab_closed:  { type, tab_id, workspace_id }
```

Both fields needed are present with no extra lookup required (unlike pane
events, which only carry `pane_id` + `workspace_id` and need a separate
`pane get` call to resolve `tab_id`).

Live shape reference (`herdr tab list --workspace w1`):

```json
{"tab_id":"w1:t1","workspace_id":"w1","label":"notes","focused":false,...}
{"tab_id":"w1:t2","workspace_id":"w1","label":"config","focused":true,...}
```

## Design

Structurally identical to `third774.last-workspace`
(`~/.config/herdr/plugins/github/third774.last-workspace-5de7aeab3665/src/lib.rs`),
one level down:

- State: a map keyed by `workspace_id -> { current_tab_id, last_tab_id }`
  (third774's version is a single `Memory::Current`, since it only ever
  tracks one workspace's worth of history; this needs one entry per
  workspace so switching workspaces doesn't clobber or leak into another
  workspace's remembered tab).
- `[[events]] on = "tab.focused"` → update the entry for that event's
  `workspace_id`: shift `current_tab_id` to `last_tab_id`, set new
  `current_tab_id`. Ignore if the event's `workspace_id` isn't the
  currently-focused workspace (staleness guard, same pattern as third774's
  `focused()`).
- `[[events]] on = "tab.closed"` → same repair logic as third774's `closed()`:
  clear `last_tab_id` if it matches the closed tab, and drop/repoint
  `current_tab_id` if that's what closed.
- `[[actions]] id = "toggle"` → look up the entry for the current
  `workspace_id` (via `HERDR_WORKSPACE_ID` env var, context = `["global",
  "tab"]`), confirm `last_tab_id` still exists in `tab list --workspace
  <id>`, then `herdr tab focus <last_tab_id>`.
- Manifest id: `local.last-tab` (following the `local.*` convention already
  used for `local.vim-navigator`).

Because state is keyed per-workspace and `tab_focus`/`tab list` are already
workspace-scoped by tab-ID namespace (`w1:t2` etc.), "never leaves the
current session" falls out of the design for free — there's no cross-
workspace jump to guard against separately.

## Open decision (asked, not yet answered)

Implementation language:

- **Rust, modeled on `third774.last-workspace`'s actual source** — reuse its
  locked state-file read/write, staleness-repair logic, and test structure
  almost line-for-line, just re-keyed. Consistent with the plugin already in
  use; needs a build step (`cargo build --release`), which is already a
  dependency on this machine.
- **Bash + jq** — matches the style of `local.vim-navigator` (no compile
  step), but weaker around concurrent event handling — no easy equivalent to
  the Rust plugin's `flock`-based atomic state writes.

## Next steps when resuming

1. Pick implementation language (see above).
2. Scaffold `herdr-plugin.toml` manifest (`id = "local.last-tab"`), modeled
   on `third774.last-workspace`'s manifest shape.
3. Implement `toggle` / `focused` / `closed` subcommands.
4. `herdr plugin link <path>` locally to test before considering `herdr
   plugin install` from a pushed repo.
5. Bind it in `config.toml`, e.g.:
   ```toml
   [[keys.command]]
   key = "prefix+l"
   type = "plugin_action"
   command = "local.last-tab.toggle"
   description = "last tab"
   ```
   (would replace the current native `last_pane = "prefix+l"` binding, or
   move to a different key if both are still wanted).
6. Update this repo's `README.md` plugin-install section once it's a real,
   installed/linked plugin.

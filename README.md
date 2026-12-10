# herdr config

Personal [herdr](https://herdr.dev) config, tracked so it can be pulled down
onto other machines. Only `config.toml` and `local-plugins/` are version-controlled — everything
else in this directory (`plugins.json`, `session.json`, `*.log`, `*.sock`,
`plugins/`) is regenerated locally by herdr and is gitignored. See
`.gitignore` for the full list.

## Setup on a new machine

1. Install herdr itself: https://herdr.dev

2. Clone this repo to `~/.config/herdr` (or `$HERDR_CONFIG_PATH`'s directory
   if that env var is set):

   ```bash
   git clone <this-repo-url> ~/.config/herdr
   ```

3. Install the plugins referenced by `config.toml`'s `[[keys.command]]`
   entries. Plugin IDs are declared by each plugin's own manifest, so
   installing from the same source reproduces the same ID `config.toml`
   expects — no further wiring needed.

   ```bash
   # Vim-aware pane navigation (ctrl+h/j/k/l) -> plugin id "local.vim-navigator"
   herdr plugin install bojackduy/nvim-herdr-navigation/herdr-vim-navigator \
     --ref 7798a2f027465698cb1a51695327e138319f61f3

   # Last-workspace toggle (prefix+shift+l) -> plugin id "third774.last-workspace"
   # Builds from source: requires a local Rust/Cargo toolchain.
   herdr plugin install third774/herdr-last-workspace \
     --ref 8b55ebf15deaa52b49ff1c2500aab0c19c729420
   ```

   Link the in-repo last-tab plugin (`prefix+l`; plain Python 3, no build
   step) -> plugin id "local.last-tab":

   ```bash
   herdr plugin link ~/.config/herdr/local-plugins/last-tab
   ```

   The `--ref` pins are optional (drop them to track each plugin's latest
   default branch instead of this exact known-working commit).

4. Verify both installed and enabled:

   ```bash
   herdr plugin list
   ```

5. Start herdr, or if a server is already running from before you dropped in
   the new `config.toml`, reload it instead of restarting:

   ```bash
   herdr server reload-config
   ```

6. Sanity-check the config parses cleanly:

   ```bash
   herdr config check
   ```

## Notes

- `config.toml` binds prefix-mode actions in a tmux-like style (`prefix+%` /
  `prefix+"` for splits, `prefix+(`/`prefix+)` for workspace navigation,
  `prefix+comma` to rename a tab, `alt+1..9` (no prefix) to jump straight to
  agent 1-9, etc.) — read the file's inline comments for the full picture.
- `prefix+l` toggles to the previously focused **tab in the current
  workspace**, like tmux's `last-window`. It's handled by
  `local-plugins/last-tab`, which keeps per-workspace tab history from
  `tab.focused` / `tab.closed` events, so it never jumps to another workspace.
  herdr's native `last_pane` (global across workspaces) is left unbound; use
  ctrl+h/j/k/l to move between panes.
- If a plugin's upstream repo moves or a pinned commit disappears, reinstall
  with `herdr plugin install <owner>/<repo>[/<subdir>]` (no `--ref`) to pick
  up its current default branch, then diff `herdr plugin list` against the
  ids/actions `config.toml` expects.

# 03 — TOML config

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#1 — Bootstrap + region capture spine](./01-bootstrap-region-capture.md)

## What to build

A hand-editable TOML config at `~/.config/mira/config.toml`.
Created with sane defaults on first daemon start. Loaded once at
startup. Honored by the capture flow.

Fields the daemon must support in v1:

- `save_dialog_default_folder` — default `~/Downloads/`.
- `retention_days` — default `30`.
- `auto_copy_on_capture` — default `true`.
- `history_dir` — default `~/.local/share/mira/`.
- `keybind_labels.region` — default `"SUPER+S"` (display only,
  read by the tray menu in slice
  [#10](./10-tray-icon-menu-recent.md)).
- `keybind_labels.menu` — default `"SUPER+SHIFT+S"`.
- `history_viewer.window_width`, `history_viewer.window_height`,
  `history_viewer.window_x`, `history_viewer.window_y` —
  persisted by slice [#8](./08-history-viewer-skeleton.md). Define
  the schema now so that slice doesn't need to extend it.

End-to-end demo:

- Delete `~/.config/mira/config.toml`. Start daemon. File is
  recreated with defaults.
- Set `auto_copy_on_capture = false`, restart daemon. Capture a
  region — the file is created but the clipboard is unchanged.
- Set `retention_days = 1`, restart daemon. Old entries (>1d)
  purged on startup.
- Malformed TOML on startup → daemon prints a clear error
  citing the parse failure and exits non-zero.

## Acceptance criteria

- [ ] `internal/config` exposes `Load() (*Config, error)` and
      `Save(*Config) error` per the PRD's Key interfaces.
- [ ] First daemon start with no config file creates one with
      defaults. Subsequent starts read it.
- [ ] Missing fields in an existing config are filled with
      defaults at load time (forward compat for new fields).
- [ ] Malformed TOML produces a clear error on daemon startup;
      daemon exits non-zero.
- [ ] `auto_copy_on_capture = false` actually skips the `wl-copy`
      step in the capture flow.
- [ ] `retention_days` is honored by the sweep from slice
      [#2](./02-history-store-retention.md).
- [ ] `history_dir` overrides the default location for new
      captures and the DB file.
- [ ] Unit tests: TOML round-trip (load → modify → save →
      reload), default fill-in for missing fields, error on
      malformed file.

## Modules touched

- `internal/config` — new package.
- `internal/capture` — read `auto_copy_on_capture`, `history_dir`.
- `internal/history` — read `history_dir`, `retention_days`.
- `cmd/mira/daemon` — load config on startup; clear error on
  malformed file.

## Test prior art

Greenfield. Standard Go TOML libs work — `pelletier/go-toml/v2`
is a fine pick (matches the Go ecosystem default). Use
`t.TempDir()` for round-trip tests.

## Out of scope

- A settings GUI — explicitly v2 per PRD § Out of Scope.
- Config hot-reload — restart-required is acceptable in v1.
- Migrating an old config schema — there isn't one yet.

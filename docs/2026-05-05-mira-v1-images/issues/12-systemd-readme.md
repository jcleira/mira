# 12 — systemd-user unit + README + manual test plan

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#1 — Bootstrap + region capture spine](./01-bootstrap-region-capture.md)

## What to build

The distribution-and-docs polish slice. After this, a fresh user
can clone, build, install, and run mira end-to-end.

Deliverables:

- A systemd-user unit file template at `dist/systemd/mira.service`
  (final installed path: `~/.config/systemd/user/mira.service`).
  Auto-starts on `graphical-session.target`. Restart on failure.
  Standard journald logging.
- README expanded from the slice 1 skeleton with:
  - **Install**: `go install github.com/jcleira/mira/cmd/mira@latest`,
    copy the unit file, `systemctl --user daemon-reload`,
    `systemctl --user enable --now mira`.
  - **Setup**: run mira (or click the first-run notification),
    use the setup dialog to record keybinds, add
    `source = ~/.config/hypr/mira.conf` to hyprland.conf,
    `hyprctl reload`.
  - **Quickstart**: SUPER+S → drag → screenshot.
  - **Manual test plan**: the smoke-test checklist below, exactly
    as written so future changes can re-run it.

The manual test plan must cover, at minimum:

- **Capture** — region / full / window via both keybinds and
  tray menu.
- **Cancel** — Escape during slurp leaves no artifact.
- **Concurrent** — second capture during in-flight gets mako
  rejection.
- **Floating card** — Copy, Save, Edit (swappy round-trip), Trash,
  ✕ all behave as in the per-card spec.
- **Stack** — five rapid captures stack; scroll past
  monitor-height-100.
- **History viewer** — opens, grid loads, filters work,
  show-deleted reveals trashed entries, restore brings them back,
  double-click opens, right-click actions match the floating
  card.
- **Tray** — left-click opens history; right-click menu has all
  items; Recent submenu shows last 10; click on Recent re-shows
  the floating card; Quit shuts down cleanly.
- **First-run** — fresh user (no mira binds) sees the mako
  notification + tray ⚠; setup dialog records keybinds, writes
  side-file; after `source =` and `hyprctl reload`, warnings
  clear.
- **Daemon lifecycle** — `systemctl --user start mira`,
  `systemctl --user stop mira`, SIGTERM clean, journald shows
  the daemon's lifecycle messages.
- **Retention** — set `retention_days = 1` in config, restart,
  confirm old entries purged; restore-then-purge respects the
  same boundary.

## Acceptance criteria

- [ ] `dist/systemd/mira.service` exists, installable via copy
      to `~/.config/systemd/user/`.
- [ ] Unit auto-starts on `graphical-session.target`.
- [ ] `Restart=on-failure` is set with a sensible
      `RestartSec` (5–10s).
- [ ] `systemctl --user enable --now mira` starts the daemon;
      `systemctl --user stop mira` stops it cleanly (SIGTERM
      handler from slice [#1](./01-bootstrap-region-capture.md)
      already in place).
- [ ] README has **Install**, **Setup**, **Quickstart**, and
      **Manual test plan** sections.
- [ ] Manual test plan checklist covers the surfaces above and
      can be run end-to-end on a fresh machine.
- [ ] README's status line is updated from "WIP" to "v1 (images)
      — released" if the rest of the slices are done.

## Modules touched

- `dist/systemd/mira.service` — new file.
- `README.md` — expand the slice-1 skeleton.
- No code modules.

## Test prior art

N/A — this slice is docs and config.

## Out of scope

- AUR packaging — explicitly v2 per PRD § Out of Scope.
- A homebrew / deb / rpm package — out of v1.
- A `Makefile` or `justfile` for build automation — only add if
  it earns its weight; otherwise `go install` is the install
  story.

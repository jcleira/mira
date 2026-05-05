# 07 — Popup menu + full-screen + window capture

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#1 — Bootstrap + region capture spine](./01-bootstrap-region-capture.md), [#2 — SQLite history store + retention sweep](./02-history-store-retention.md), [#4 — Floating thumbnail card (single)](./04-floating-thumbnail-card.md)

## What to build

A second hotkey opens a popup menu where the user picks the
capture mode. Full-screen and window modes get implemented and
wired through the existing capture pipeline so all three modes
produce a card in the floating stack.

End-to-end behavior:

1. User presses the second hotkey → `mira menu` runs → daemon
   opens a layer-shell popup centered on the focused monitor with
   three options: **Region**, **Full screen**, **Window**.
2. Selecting an option closes the popup, waits 200 ms (so the
   popup-close animation isn't captured), then runs the chosen
   capture.
3. **Region**: routes to the existing flow from slice
   [#1](./01-bootstrap-region-capture.md).
4. **Full screen**: `grim -o <focused-monitor>`. Multi-monitor
   selector is v2 per PRD § Out of Scope.
5. **Window**: pulls visible windows on the focused monitor from
   `hyprctl clients -j`, feeds their rectangles to `slurp -r`
   (snap-to-rectangles mode), uses the picked geometry with
   `grim -g`.
6. All three modes flow through the same downstream pipeline:
   wl-copy → DB insert → thumbnail card.
7. Cancellation (Escape during slurp) is silent — no card, no DB
   row, no notification.

This slice introduces `internal/hyprland`: a thin wrapper over
`hyprctl` providing `Binds()`, `Monitors()`, `Clients()`,
`ActiveMonitor()`. Only `Clients()` and `ActiveMonitor()` are
needed in this slice; `Binds()` is used in slice
[#11](./11-first-run-setup.md). Implement all four now since
they share the same JSON-decoder spine.

## Acceptance criteria

- [ ] `mira menu` opens a layer-shell popup with three options
      (Region, Full screen, Window) on the focused monitor.
- [ ] Popup is keyboard-navigable; Escape closes it without
      capture.
- [ ] Selecting Region triggers existing region flow.
- [ ] Selecting Full screen waits 200 ms after popup-close, then
      `grim -o <focused-monitor>`. Resulting card appears in the
      floating stack.
- [ ] Selecting Window: user clicks a window (snapping to its
      rectangle from `hyprctl clients -j`); resulting card
      appears in the stack.
- [ ] Window mode lists only visible windows on the focused
      monitor (not minimized, not on other workspaces).
- [ ] Each mode's DB row records the correct `mode` (region /
      full / window) and, for window mode, the captured window's
      title or address.
- [ ] Escape at any selection step → silent abort; pipeline
      cleans up without surfacing an error.
- [ ] Unit tests for `internal/hyprland` — fake `hyprctl` runner
      returning canned JSON; assert parsing of `binds`,
      `monitors`, `clients`, and the "no mira binds present"
      detection used by slice [#11](./11-first-run-setup.md).
- [ ] `internal/capture` tests extended for full and window modes
      via the fake command runner.

## Modules touched

- `internal/ui/menu` — new package; layer-shell popup with mode
  options.
- `internal/capture` — full and window capture modes added.
- `internal/hyprland` — new package; `hyprctl` wrapper.
- `cmd/mira/menu` — new subcommand; thin CLI that opens the
  popup via the daemon.

## Test prior art

`internal/hyprland` follows the fake-command-runner pattern from
slices 1 and 5. Canned JSON fixtures live in
`internal/hyprland/testdata/`.

UI tests are manual.

## Out of scope

- Multi-monitor full-screen picker — explicitly v2 per PRD § Out
  of Scope (v1 captures the focused monitor only).
- Per-capture cursor toggle — v1 globally excludes the cursor.
- Recording (mp4 / gif) — v2.

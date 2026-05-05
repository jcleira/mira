# 04 — Floating thumbnail card (single)

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#1 — Bootstrap + region capture spine](./01-bootstrap-region-capture.md), [#2 — SQLite history store + retention sweep](./02-history-store-retention.md), [#3 — TOML config](./03-toml-config.md)

## What to build

A single layer-shell window anchored bottom-left of the focused
monitor, displaying one thumbnail card per the most recent
capture. This slice introduces GTK4 + gtk4-layer-shell into the
daemon and proves the full UI spine works.

End-to-end behavior:

1. User runs `mira capture region` (existing slice 1 flow).
2. Capture succeeds → DB row inserted (existing slice 2 flow).
3. A thumbnail card appears in the bottom-left corner of the
   focused monitor with:
   - Preview of the screenshot, scaled to ~280×180 px.
   - 20 px margin from screen edges.
   - An ✕ close button.
4. Clicking the preview area opens the file via `xdg-open`.
5. Clicking ✕ removes the card from the screen — the underlying
   file and DB row are untouched.

The card persists across focus changes — it is on the overlay
layer with pointer events on, keyboard interactivity off.

This slice introduces the GTK4 main loop into the daemon. The
daemon has so far been a plain Go program; now it also runs the
GTK loop. Decide where to host the loop (on the main goroutine
with the IPC server moved to a worker, or via `glib.IdleAdd`
shim) and document the choice in the package docs of
`internal/ui/thumbnail`.

## Acceptance criteria

- [ ] After a successful region capture, a single card appears
      bottom-left on the focused monitor.
- [ ] Card preview is scaled to ~280×180 px, with 20 px margin
      from the screen edges.
- [ ] Card uses overlay layer, pointer events on, keyboard
      interactivity off.
- [ ] Click on the preview area → `xdg-open <path>`.
- [ ] ✕ button removes the card; DB row and file remain.
- [ ] Card persists across other window focus changes.
- [ ] A second capture replaces the existing card (the stack
      lands in slice [#6](./06-floating-stack-concurrent.md) — for
      now, single card only is acceptable).
- [ ] No GTK rendering tests in this slice (per PRD § Modules
      without unit tests). Manual test plan documented in the
      package's README/comments.

## Modules touched

- `internal/ui/thumbnail` — new package; layer-shell window,
  card widget, thumbnail rendering.
- `cmd/mira/daemon` — host GTK main loop alongside IPC server.
- `internal/capture` — post-capture hook that hands the entry to
  the thumbnail UI.

## Test prior art

GTK rendering is not unit-tested per the PRD. Manual smoke test
only. For non-rendering logic in this package (e.g. card-state
machine, image scaling math) write small unit tests that run
without a display.

## Out of scope

- Copy / Save / Edit / Trash buttons — slice [#5](./05-card-actions.md).
- Multiple cards stacking — slice [#6](./06-floating-stack-concurrent.md).
- Slide-in / fade-out animation — slice [#6](./06-floating-stack-concurrent.md).
- Concurrent-capture rejection mako — slice [#6](./06-floating-stack-concurrent.md).
- Full-screen / window capture flows — slice [#7](./07-popup-menu-full-window.md).

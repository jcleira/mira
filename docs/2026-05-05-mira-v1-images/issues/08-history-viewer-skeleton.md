# 08 — History viewer skeleton

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#2 — SQLite history store + retention sweep](./02-history-store-retention.md), [#3 — TOML config](./03-toml-config.md)

## What to build

A regular GTK4 toplevel window (not layer-shell — needs keyboard
input, resize, tile-friendly behavior) that displays the user's
screenshot history as a grid.

End-to-end behavior:

1. User runs `mira history` → daemon opens the history viewer.
2. Window shows a grid (4 columns by default, reflows on resize)
   of the last 30 days of screenshots.
3. Each tile contains: thumbnail preview, relative timestamp
   ("2h ago"), mode badge (region / full / window), and an
   "edited" tag if the entry has `edited_from` set.
4. Header bar has an **Open folder** button that runs
   `xdg-open ~/.local/share/mira/`.
5. When there are no entries, the grid area shows an empty-state
   hint: "No screenshots yet. Press SUPER+S to take one." (Use
   the keybind label from `config.keybind_labels.region`, fall
   back to "your configured shortcut" if unset.)
6. Window size and position are persisted to `config.toml`
   (fields defined in slice [#3](./03-toml-config.md)) on close
   and restored on next open.

This slice does NOT include filters, the "Show deleted" toggle,
sort, right-click context menu, or double-click-to-open. Those
land in slice [#9](./09-history-viewer-filters-actions.md).

## Acceptance criteria

- [ ] `mira history` opens a resizable GTK4 toplevel window.
- [ ] Grid displays the last 30 days of (non-deleted) entries.
- [ ] Default 4 columns; reflows on resize.
- [ ] Each tile shows preview, relative timestamp, mode badge,
      "edited" tag where applicable.
- [ ] Open folder button runs `xdg-open` on the history dir.
- [ ] Empty state shows when there are zero entries; uses the
      configured region keybind label.
- [ ] Window size and position persist to `config.toml` and are
      restored on next open.
- [ ] Tile previews are loaded lazily (don't decode every PNG up
      front — the user may have hundreds).

## Modules touched

- `internal/ui/history` — new package; GTK4 toplevel grid viewer.
- `cmd/mira/history` — new subcommand; thin CLI that opens the
  viewer via the daemon.
- `internal/config` — read/write the window-state fields defined
  in slice [#3](./03-toml-config.md).

## Test prior art

UI tests manual per PRD. Lazy-loading logic for previews
(scheduling decoder work off the GTK main thread) is testable in
isolation if implemented as a separate piece.

## Out of scope

- Date filter, mode filter, show-deleted toggle, sort —
  slice [#9](./09-history-viewer-filters-actions.md).
- Right-click context menu actions — slice
  [#9](./09-history-viewer-filters-actions.md).
- Double-click → `xdg-open` — slice
  [#9](./09-history-viewer-filters-actions.md).
- Bulk multi-select — explicitly v2 per PRD § Out of Scope.

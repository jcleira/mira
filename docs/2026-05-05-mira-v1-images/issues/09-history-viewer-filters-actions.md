# 09 — History viewer filters + actions

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#5 — Card actions: Copy / Save / Edit / Trash](./05-card-actions.md), [#8 — History viewer skeleton](./08-history-viewer-skeleton.md)

## What to build

Round out the history viewer with filters, sort, the
"Show deleted" toggle, right-click actions, and double-click
open. After this slice, the viewer is feature-complete for v1.

Header bar additions:

- **Date filter**: All / 24h / 7d / 30d.
- **Mode filter**: All / Region / Full / Window.
- **Show deleted** toggle: when on, soft-deleted entries are
  surfaced (with a visual distinction — e.g. dimmed thumbnail or
  a "deleted" badge).
- **Sort**: newest / oldest.
- (Open folder button from slice
  [#8](./08-history-viewer-skeleton.md) remains.)

Selection and per-item actions:

- Single-select on click.
- Right-click on a tile → context menu:
  - Non-deleted: **Copy / Save As / Edit / Delete**
  - Deleted (visible only when "Show deleted" is on):
    **Copy / Save As / Edit / Restore**
- Double-click a tile → `xdg-open <path>`.
- Restore clears `deleted_at`, moves the file back from `.trash/`
  to the history root (re-uses
  `history.Restore(id)` from slice
  [#2](./02-history-store-retention.md)).
- Copy / Save / Edit / Delete re-use the action handlers factored
  out in slice [#5](./05-card-actions.md).

## Acceptance criteria

- [ ] Date filter narrows the grid to the selected range.
- [ ] Mode filter narrows to the selected mode.
- [ ] Filters compose (date AND mode AND deleted-state).
- [ ] Sort newest / oldest changes the order.
- [ ] "Show deleted" toggle reveals soft-deleted entries with a
      clear visual distinction.
- [ ] Right-click context menu shows the right actions for the
      tile's state (Delete vs Restore).
- [ ] Each context-menu action uses the same handler as the
      thumbnail card's action (factored out in slice
      [#5](./05-card-actions.md) — verify the implementation
      shares code, not parallel paths).
- [ ] Double-click → `xdg-open <path>`.
- [ ] Restore moves the file back from `.trash/` and clears
      `deleted_at`; the entry then appears in the non-deleted
      view.
- [ ] Filtering hides empty states gracefully (e.g. "No
      screenshots in the last 24h").

## Modules touched

- `internal/ui/history` — header-bar widgets, context menu, dbl-
  click handler.
- `internal/history` — `List(filter)` already supports the needed
  filters from slice [#2](./02-history-store-retention.md).
- Reused: `internal/clipboard`, `internal/editor`,
  `internal/history`.

## Test prior art

UI manual. The filter→`history.List` translation logic (which
filter button maps to which `Filter` struct) is testable in
isolation.

## Out of scope

- Bulk multi-select — explicitly v2 per PRD § Out of Scope.
- Drag-and-drop to a file manager — v2.

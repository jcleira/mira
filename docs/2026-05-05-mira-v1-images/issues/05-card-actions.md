# 05 — Card actions: Copy / Save / Edit / Trash

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#2 — SQLite history store + retention sweep](./02-history-store-retention.md), [#4 — Floating thumbnail card (single)](./04-floating-thumbnail-card.md)

## What to build

Wire the four action buttons on the thumbnail card so each does
its full job:

- **Copy** — re-invokes `wl-copy` with the file's bytes. Useful
  if the user has copied something else since capture.
- **Save** — opens a GTK file chooser dialog defaulting to
  `~/Downloads/` (read from
  `config.save_dialog_default_folder`). Writes a copy to the
  chosen path. Original file in the history dir is untouched.
- **Edit** — spawns `swappy -f <path>`. Watches for swappy's
  output file. When it appears, inserts a new history row with
  `edited_from = <original_id>`. The original is preserved
  untouched. The new entry surfaces as its own thumbnail card,
  visually marked as "edited".
- **Trash** — calls `history.SoftDelete(id)` (from slice
  [#2](./02-history-store-retention.md)), which moves the file to
  `.trash/` and sets `deleted_at`. The card is removed from the
  screen.

The ✕ close button from slice [#4](./04-floating-thumbnail-card.md)
remains — it removes the card without touching the file or DB.

`internal/editor` is a new module wrapping `swappy`. Its
contract: `editor.Edit(path) (newPath string, err error)` —
spawns swappy, blocks until the edited file appears (file watcher
or a timeout-based poll, implementer's call), returns the new
path.

## Acceptance criteria

- [ ] Copy button → image is on the clipboard (verify by pasting
      into another app).
- [ ] Save button → GTK file chooser opens at the path from
      `config.save_dialog_default_folder`. Confirming writes a
      copy of the file to the chosen path.
- [ ] Edit button → swappy launches with the file. After saving
      in swappy, a new card appears with the edited image. The
      new history row has `edited_from = <original_id>`. Original
      row and file are untouched.
- [ ] Edited cards display an "edited" visual badge.
- [ ] Trash button → file moves to `.trash/`, DB row gets
      `deleted_at`, card removed from screen.
- [ ] ✕ button continues to work as in slice
      [#4](./04-floating-thumbnail-card.md): card removed only.
- [ ] Unit tests for `internal/editor` — fake swappy runner that
      writes a fake output file; assert `Edit` returns the new
      path only after the output file exists, and propagates a
      clear error if swappy exits without writing.
- [ ] Save uses the `internal/clipboard` module's existing fake
      runner test pattern only if Save needs clipboard
      interaction (it does not — but keep the symmetry in mind
      for future).

## Modules touched

- `internal/ui/thumbnail` — wire buttons to handlers.
- `internal/editor` — new package wrapping `swappy`.
- `internal/clipboard` — reuse for Copy.
- `internal/history` — `SoftDelete` for Trash; `Insert` with
  `edited_from` for Edit.

## Test prior art

`internal/editor` follows the fake-runner pattern from slices 1's
`internal/capture` and `internal/clipboard`. Use `t.TempDir()` to
host the fake swappy output.

## Out of scope

- Floating stack of multiple cards — slice
  [#6](./06-floating-stack-concurrent.md).
- Concurrent-capture rejection — slice
  [#6](./06-floating-stack-concurrent.md).
- Restore action on deleted entries — slice
  [#9](./09-history-viewer-filters-actions.md).
- The same actions on the history viewer's right-click context
  menu — slice [#9](./09-history-viewer-filters-actions.md). The
  action handlers should be factored so that slice can re-use
  them.

# 02 — SQLite history store + retention sweep

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#1 — Bootstrap + region capture spine](./01-bootstrap-region-capture.md)

## What to build

Persistent metadata for every screenshot in a SQLite database, and
automatic cleanup after 30 days.

End-to-end behavior:

- After each successful region capture, the daemon inserts a row
  recording the file's path, mode, monitor, optional window,
  geometry, timestamp.
- Soft-deleting an entry sets `deleted_at` and moves the file from
  `~/.local/share/mira/` to `~/.local/share/mira/.trash/`.
- Restoring an entry clears `deleted_at` and moves the file back.
- A retention sweep purges expired entries:
  - Soft-deleted rows whose `deleted_at` is older than 30 days
    are deleted (DB row + file under `.trash/`).
  - Non-deleted rows whose `created_at` is older than 30 days
    are deleted (DB row + file under history root).
- The sweep runs on daemon startup and after every successful
  capture.

This slice has no UI surface — the floating card lands in slice
[#4](./04-floating-thumbnail-card.md). Verification is via direct
SQLite inspection (`sqlite3 ~/.local/share/mira/history.db`) and
unit tests.

The store interface is `history.Store` from the PRD's Key
interfaces section: `Insert(meta) (id int64, err error)`,
`List(filter) ([]Entry, error)`, `Get(id) (Entry, error)`,
`SoftDelete(id) error`, `Restore(id) error`,
`Purge(olderThan time.Duration) (int, error)`.

`Insert` should accept the metadata that `capture.Result`
produces. Plan the schema so future slices can add `edited_from`
(slice [#5](./05-card-actions.md)) without a migration.

## Acceptance criteria

- [ ] Schema for `entries` table with at minimum: `id`, `path`,
      `mode`, `monitor`, `window`, `created_at`, `deleted_at`,
      `edited_from` (NULL for now), `width`, `height`. Exact
      column names left to implementer judgment.
- [ ] DB file at `~/.local/share/mira/history.db`, created on
      first daemon start.
- [ ] After region capture, a row exists with the right `mode`,
      `path`, `created_at`, `width`, `height`.
- [ ] `SoftDelete(id)` sets `deleted_at` to now, moves the file to
      `~/.local/share/mira/.trash/` preserving the basename.
- [ ] `Restore(id)` clears `deleted_at`, moves the file back to
      `~/.local/share/mira/`.
- [ ] `Purge(30 * 24h)` removes all rows + files where
      `created_at` (or `deleted_at`, if set) is older than the
      cutoff; returns the count purged.
- [ ] Retention sweep runs on daemon startup and after each
      successful capture.
- [ ] `List(filter)` supports filtering by date range, mode, and
      `include-deleted`. Sort by `created_at DESC` by default.
      Future slices ([#9](./09-history-viewer-filters-actions.md))
      will rely on this.
- [ ] Unit tests against a real SQLite tempfile in `t.TempDir()`:
      Insert+Get round-trip, List with filters, SoftDelete moves
      file, Restore moves file back, Purge boundary at exactly
      30d (just-inside vs just-outside).

## Modules touched

- `internal/history` — new package: store interface + SQLite
  implementation + filesystem moves.
- `internal/capture` — call `history.Insert` post-capture; trigger
  sweep after.
- `cmd/mira/daemon` — call sweep on startup.

## Test prior art

Greenfield. PRD mandates real SQLite (no mocks) in `t.TempDir()`
— same engine as production. Use `modernc.org/sqlite` (pure-Go,
already in the stack decision).

## Out of scope

- The `edited_from` write-path lands in slice
  [#5](./05-card-actions.md) — leave the column nullable, no UX.
- `include-deleted` filter exposure in any UI — slice
  [#9](./09-history-viewer-filters-actions.md).
- Recent-10 query for the tray — wired in slice
  [#10](./10-tray-icon-menu-recent.md).

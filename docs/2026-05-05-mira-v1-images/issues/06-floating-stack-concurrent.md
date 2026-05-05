# 06 — Floating stack + animation + concurrent rejection

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#5 — Card actions: Copy / Save / Edit / Trash](./05-card-actions.md)

## What to build

Multiple concurrent cards in a vertical stack, smooth animation,
and a polite rejection notification when a second capture is
attempted while the first is still running.

End-to-end behavior:

- **Stack**: take 5 region screenshots in succession. Five cards
  appear in the bottom-left, newest closest to the corner (i.e.
  prepended at the bottom). Each card retains its full action
  set from slice [#5](./05-card-actions.md). ✕ on any card
  removes only that card. The underlying screenshots are
  untouched.
- **Scroll**: when the stack height exceeds
  `monitor.height - 100px`, the inner box is wrapped in a
  `gtk.ScrolledWindow` with that max height. Older cards are
  reachable via internal scroll.
- **Animation**: each new card slides in via `gtk.Revealer`;
  ✕ fades the card out before removal. Animation duration
  ~150–250 ms (implementer's call within that range).
- **Concurrent rejection**: if a second capture is initiated
  while the first is still running (slurp open, swappy still
  awaited, grim still encoding), the daemon rejects the new
  capture and shows a mako notification: "capture in progress,
  try again in a moment". Crucially: a capture being shown as a
  card on screen is NOT "in progress" — only the active capture
  pipeline is. So the user can pile up many cards as long as
  each capture finishes before the next starts.

The capture pipeline gains a mutex (or a single-slot semaphore
/ channel — implementer's call) that distinguishes "actively
capturing" from "idle, with cards visible".

## Acceptance criteria

- [ ] Five rapid region captures (each completed before the next
      starts) produce a stack of 5 cards, newest at the bottom.
- [ ] ✕ on any card removes only that card; others remain.
- [ ] Stack with content height > `monitor.height - 100px` wraps
      in a scrolled window with that max height; older cards
      reachable via scroll.
- [ ] New cards animate in (slide / fade); ✕ animates out before
      removal.
- [ ] Triggering a second capture while the first is still
      mid-pipeline (slurp open, swappy spawning, grim writing)
      produces a mako notification "capture in progress, try
      again in a moment". No second card appears.
- [ ] After the in-flight capture completes, a new capture
      proceeds normally — there is no "stuck" state.
- [ ] Cards persist until each is explicitly dismissed (✕ or one
      of the destructive actions from slice
      [#5](./05-card-actions.md)).

## Modules touched

- `internal/ui/thumbnail` — single-card window becomes a
  multi-card stack with a `gtk.Box` of `gtk.Revealer`-wrapped
  cards inside an optional `gtk.ScrolledWindow`.
- `internal/capture` — single-slot capture mutex and the
  rejection path that triggers the mako notification.

## Test prior art

UI testing remains manual per PRD. The capture-mutex logic is
testable in isolation: write a unit test in `internal/capture`
that asserts a second `Capture` call while one is in flight
returns a "busy" error (without invoking the real slurp/grim).

## Out of scope

- Drag-and-drop from the floating stack — explicitly v2 per PRD §
  Out of Scope.
- Bulk actions across cards — not in v1.

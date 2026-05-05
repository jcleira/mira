# 10 — Tray icon (SNI) + menu + Recent

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#3 — TOML config](./03-toml-config.md), [#4 — Floating thumbnail card (single)](./04-floating-thumbnail-card.md), [#8 — History viewer skeleton](./08-history-viewer-skeleton.md)

## What to build

A waybar tray icon for mira via the StatusNotifierItem D-Bus
protocol. Left-click opens the history viewer. Right-click opens
the full menu. After this slice, every entry point to mira is
reachable from the tray.

Tray menu (right-click):

- **Take screenshot ▶**
  - Region (`<region-keybind-label>` inline, e.g. "Region (SUPER+S)")
  - Full screen
  - Window
- **Recent ▶** — last 10 captures (non-deleted), each labeled
  `<relative-time> · <mode>` (e.g. "2m ago · region"). Click → re-
  shows that screenshot's floating thumbnail card with the full
  action set (so the user can Copy/Save/Edit/Trash a past
  capture).
- **Open history…** — opens the history viewer (same as left-
  click).
- **Configure keybindings…** — opens the setup dialog. (The
  ⚠ prefix wiring lands in slice
  [#11](./11-first-run-setup.md).)
- **Quit** — clean shutdown: close socket, flush DB, stop GTK
  loop, exit 0.

Inline keybind labels for the Take screenshot submenu items come
from `config.keybind_labels.region` and `config.keybind_labels.menu`.
If the user hasn't run setup, those defaults are
"SUPER+S" / "SUPER+SHIFT+S" — display them anyway. The "really
unconfigured" warning is the ⚠ prefix from slice
[#11](./11-first-run-setup.md).

Use the stock icon name `applets-screenshooter` per PRD § Out of
Scope (custom icon asset is v2).

## Acceptance criteria

- [ ] Tray icon appears in waybar after daemon start.
- [ ] Left-click on tray icon → history viewer opens.
- [ ] Right-click → full menu shown with all items above.
- [ ] Take screenshot submenu items show inline keybind labels
      from config.
- [ ] Take screenshot ▸ Region triggers region capture (same as
      `mira capture region`).
- [ ] Take screenshot ▸ Full triggers full-screen capture.
- [ ] Take screenshot ▸ Window triggers window capture.
- [ ] Recent submenu shows up to 10 most recent (non-deleted)
      captures, each labeled `<relative-time> · <mode>`.
- [ ] Click on Recent item re-shows that screenshot's floating
      card with the full action set; clicking the same item
      again does NOT duplicate the card (idempotent re-show, or
      duplicate is acceptable per implementer judgment — PRD
      doesn't pin this).
- [ ] Open history… opens the history viewer.
- [ ] Configure keybindings… opens the setup dialog (no-op until
      slice [#11](./11-first-run-setup.md) ships its UI).
- [ ] Quit shuts down the daemon cleanly: socket closed, DB
      checkpointed, exit 0.

## Modules touched

- `internal/ui/tray` — new package; SNI service via
  `github.com/godbus/dbus/v5`.
- `internal/history` — Recent-10 query (use `List` with a limit /
  sort).
- `internal/config` — read keybind labels.
- `internal/ui/thumbnail` — re-show entry by id (refactor card
  creation to accept a history `Entry`, not just the freshly-
  captured `Result`).
- `internal/ipc` — daemon handlers for the tray-triggered
  actions.

## Test prior art

D-Bus integration testing requires a session bus per PRD §
Modules without unit tests — manual test in waybar. The Recent-
list rendering (formatting "<relative-time> · <mode>" strings)
is testable in isolation.

## Out of scope

- Custom tray icon asset — v2 per PRD § Out of Scope.
- Recent submenu thumbnail icons — v2 per PRD (text-only labels
  in v1).
- ⚠ prefix on Configure keybindings… — slice
  [#11](./11-first-run-setup.md) wires this when it has the
  detection logic.

# mira v1 (images)

## Problem Statement

I'm a software engineer who recently migrated from macOS to Arch Linux + Hyprland for my personal workstation. On macOS I relied on **CleanShot** for taking and managing screenshots — the experience that mattered:

- Press a hotkey → drag a region → screenshot is taken.
- A small floating thumbnail appears in the bottom-left with quick actions (copy, save, annotate, delete).
- A tray icon gives me access to a history of recent screenshots, all reachable with the same actions.

On Arch I have powerful primitives (`grim`, `slurp`, `swappy`, `hyprctl`, `wf-recorder`, `wl-copy`) but they're disconnected. There's no single tool that wraps them in a CleanShot-like workflow with a floating thumbnail stack, history, and tray integration. Existing community options (hyprshot, grimblast, etc.) are either capture-only or lack the persistent floating thumbnail UX.

## Solution

**mira** — a single Go binary that runs as a systemd-user daemon on Hyprland and provides:

- A **thin CLI** invoked from Hyprland keybinds (`mira capture region`, `mira menu`).
- A **layer-shell floating thumbnail stack** anchored to the bottom-left of the screen, persistent until explicitly dismissed, with per-card actions (Copy, Save, Edit, Trash, ✕).
- A **layer-shell popup menu** (second-hotkey) for choosing capture mode (Region, Full screen, Window).
- A **tray icon** in waybar (StatusNotifierItem D-Bus protocol) with: Take screenshot ▶, Recent ▶ (last 10), Open history…, Configure keybindings…, Quit. Left-click opens the history viewer.
- A **regular GTK4 history viewer** with a grid of the last 30 days of screenshots, filters by date and mode, single-select context menu, soft-delete recovery (Show deleted toggle), and "Open folder" action.
- A **first-run setup dialog** that detects whether Hyprland keybinds are configured and walks the user through setting them up (with a key recorder widget). Writes a side-file at `~/.config/hypr/mira.conf` that the user adds with one `source =` line to their main config.
- A **30-day retention** sweep that purges expired entries automatically.

The capture pipeline shells out to `slurp`, `grim`, `hyprctl`, `swappy`, and `wl-copy`. mira coordinates them under a single UX.

The name **mira** is the Spanish imperative "Look!" — also the variable star Mira ("the wonderful").

## User Stories

### Capture

1. As a user, I want to press a configured hotkey and drag a rectangle on screen, so that I can quickly capture a region of my screen.
2. As a user, I want a separate hotkey to open a popup menu with capture mode options (Region, Full screen, Window), so that I can choose without remembering multiple shortcuts.
3. As a user, I want full-screen capture to wait briefly after the popup closes, so that the popup itself doesn't appear in the screenshot.
4. As a user, I want to pick a specific window to capture (snapping to window edges), so that I get a clean window screenshot without manual cropping.
5. As a user, I want to press Escape during region or window selection, so that I can silently cancel the capture without leaving any artifact.
6. As a user, I want my screenshot automatically copied to the clipboard on capture, so that I can paste it immediately into chats or documents without an extra click.
7. As a user, I want a brief notification when a second capture is attempted while the first is still in progress, so that I understand why nothing happened (rather than silent failure).

### Floating thumbnail

8. As a user, I want a small thumbnail of my screenshot to appear in the bottom-left corner after capture, so that I have visual confirmation and immediate access to actions.
9. As a user, I want the thumbnail to stay visible until I dismiss it explicitly, so that I can come back to it after attending to other things without losing it.
10. As a user, I want to take multiple screenshots in succession and see them stack vertically (newest closest to the corner), so that I can work through several captures without losing earlier ones.
11. As a user, I want the stack to scroll internally if it grows taller than my screen, so that even with many captures I retain access to all of them.
12. As a user, I want each card to have a Copy button, so that I can re-copy to clipboard if I've copied something else in the meantime.
13. As a user, I want each card to have a Save button that opens a file chooser dialog defaulting to ~/Downloads/, so that I can save the screenshot somewhere durable with a meaningful name.
14. As a user, I want each card to have an Edit button that opens swappy with my screenshot, so that I can annotate it with arrows, text, and shapes.
15. As a user, I want each card to have a Trash button that soft-deletes the screenshot (recoverable for 30 days), so that I can quickly remove unwanted shots without fearing a permanent mistake.
16. As a user, I want each card to have an ✕ close button that removes only the floating card without deleting the screenshot, so that I can clear my screen while preserving history.
17. As a user, I want clicking the thumbnail preview to open the screenshot in my system image viewer (xdg-open), so that I can view it at full resolution.
18. As a user, I want the swappy "Edit" output saved as a new history entry tagged "edited from #N", so that I retain the original alongside the annotated version.
19. As a user, I want the floating stack to slide in and fade out smoothly, so that the UX feels native rather than abrupt.

### History viewer

20. As a user, I want to open a window showing all my screenshots from the last 30 days in a grid layout, so that I can browse and find a past capture visually.
21. As a user, I want to filter the history by date (24h / 7d / 30d / All), so that I can narrow down to the time range I care about.
22. As a user, I want to filter the history by capture mode (region / full / window), so that I can find a specific kind of shot more quickly.
23. As a user, I want to right-click a history item to see the same actions (Copy, Save, Edit, Trash) as on the floating card, so that I never need to remember different action paths.
24. As a user, I want to double-click a history item to open it in the system image viewer, so that I can view at full resolution without extra steps.
25. As a user, I want a "Show deleted" toggle that surfaces soft-deleted items, so that I can recover an accidental delete within the 30-day window.
26. As a user, I want a "Restore" action on deleted items, so that I can undo a Trash action.
27. As a user, I want an "Open folder" button that opens the history directory in my file manager, so that I can do bulk file operations the way I'm used to.
28. As a user, I want the history viewer to remember its window size and position, so that I don't have to resize it every time.
29. As a user, I want an empty state with a hint message when I have no screenshots yet, so that on first install I'm not staring at a blank window.

### Tray

30. As a user, I want a screenshot icon in waybar that I can left-click to open the history viewer, so that I can browse past captures without keybinds.
31. As a user, I want right-clicking the tray icon to show a menu with Take screenshot ▶ (Region/Full/Window), Recent ▶ (last 10), Open history…, Configure keybindings…, and Quit, so that all entry points to mira are reachable from one place.
32. As a user, I want the "Take screenshot" submenu items to show their keybinds inline (e.g. "Region (SUPER+S)"), so that I can learn or recall my own shortcuts.
33. As a user, I want the "Recent" submenu to show the last 10 captures with timestamp and mode (e.g. "2m ago · region"), so that I can quickly jump to one without opening a window.
34. As a user, I want clicking a Recent item to re-show its floating thumbnail card with full actions, so that I can perform the same Copy/Save/Edit/Trash actions on past captures.
35. As a user, I want "Configure keybindings…" to show a "⚠" prefix when no binds are detected, so that I'm prompted to set up shortcuts on first run.
36. As a user, I want "Quit" to stop the daemon cleanly, so that I can shut down mira when needed without leftover processes.

### First-run setup

37. As a user, I want a notification on first launch saying mira is installed but no keybinds are configured, with a clickable action that opens the setup dialog, so that I'm not lost about how to use the app.
38. As a user, I want a setup dialog with two rows (Region capture, Capture menu), each with a key recorder widget, so that I can set my preferred shortcuts by pressing them rather than typing keybind grammar.
39. As a user, I want a snippet preview at the bottom of the setup dialog showing the Hyprland config lines my choices generate, so that I can see what's about to be installed.
40. As a user, I want a "Copy snippet" button so that I can paste it into my own hyprland.conf if I prefer.
41. As a user, I want a "Write to ~/.config/hypr/mira.conf" button so that I can let mira write a side-file for me, after which I add a single `source =` line to my main config.
42. As a user, I want my chosen shortcuts persisted in mira's own config, so that the tray menu can display them as labels next to actions.

### Daemon lifecycle

43. As a user, I want mira to start automatically when my Hyprland session starts (via systemd-user unit), so that the tray icon and capture flow are always available.
44. As a user, I want a `mira daemon` subcommand that runs the daemon (used by systemd), so that the lifecycle is standard and inspectable with `systemctl --user`.
45. As a user, I want the CLI to print a clear error if the daemon isn't running ("daemon not running; start with: systemctl --user start mira"), so that I can recover quickly without diagnosing connection failures.
46. As a user, I want the daemon to handle SIGTERM cleanly, so that systemd shutdown is graceful (close socket, flush DB, exit).
47. As a user, I want the daemon to enforce the 30-day retention sweep on startup and after each capture, so that disk usage stays bounded automatically.

### Configuration

48. As a user, I want a TOML config file at ~/.config/mira/config.toml with sane defaults, so that I can hand-edit preferences without needing a settings GUI.
49. As a user, I want the config to expose: save dialog default folder, retention days, auto-copy on/off, history dir, and chosen keybind labels for display, so that the most-likely-to-tweak behaviors are accessible without a GUI.

### Storage

50. As a user, I want my screenshots stored in ~/.local/share/mira/, with metadata in a SQLite database, so that the history is robust to filesystem changes and queryable.
51. As a user, I want soft-deleted items moved to ~/.local/share/mira/.trash/ until the 30-day retention sweep purges them permanently, so that recovery is possible within a clear window.
52. As a user, I want filenames using ISO-style timestamps (`screenshot_2026-05-05_14-23-05.png`), so that they sort correctly in any file manager.

## Implementation Decisions

### Stack

- Language: **Go**.
- GUI: **gotk4** (`github.com/diamondburned/gotk4/pkg/gtk/v4`) + **gotk4-layer-shell** (`github.com/diamondburned/gotk4-layer-shell`) for the bottom-left floating overlay and the popup menu — uses the `gtk4-layer-shell-0` C library available on the system.
- Tray: **StatusNotifierItem** via `github.com/godbus/dbus/v5` (waybar consumes this protocol natively).
- DB: **`modernc.org/sqlite`** (pure-Go).
- CLI: **`github.com/spf13/cobra`** for subcommand routing.
- IPC: stdlib `net` + JSON over a unix socket at `$XDG_RUNTIME_DIR/mira.sock`.
- External tools shelled out to: `slurp`, `grim`, `hyprctl`, `swappy`, `wl-copy`, `xdg-open`.

### Architecture

- Single binary `mira` with cobra subcommands:
  - `mira daemon` — the long-running service (started by systemd-user unit).
  - `mira capture <region|full|window>` — thin CLI that connects to the socket, sends a capture command, and exits.
  - `mira menu` — opens the popup menu via socket.
  - `mira history` — opens the history viewer via socket.
  - `mira configure` — opens the setup dialog via socket.
- Hyprland keybinds invoke the CLI subcommands. The daemon owns all state (DB, tray icon, layer-shell windows, config).
- Daemon lifecycle: managed by `~/.config/systemd/user/mira.service`. Auto-starts on `graphical-session.target`.

### Module layout

```
cmd/mira/                  cobra entry point + subcommands
internal/capture           capture orchestration (region/full/window)
internal/history           SQLite store + filesystem blobs + retention
internal/config            TOML config load/save with defaults
internal/ipc               daemon ↔ CLI protocol (length-prefixed JSON over unix socket)
internal/hyprland          hyprctl wrapper (binds, monitors, clients)
internal/clipboard         wl-copy / wl-paste wrapper
internal/editor            swappy spawn + output watcher
internal/ui/thumbnail      layer-shell floating stack
internal/ui/menu           layer-shell popup menu (second hotkey)
internal/ui/history        regular GTK4 toplevel grid viewer
internal/ui/setup          regular GTK4 toplevel first-run dialog + key recorder
internal/ui/tray           SNI service via godbus (tray icon + menu + Recent submenu)
```

### Key interfaces (stable)

- `capture.Capture(ctx, mode) (Result, error)` where `Result` carries `Path, Mode, Monitor, Window, At, Size, Timestamp`.
- `history.Store` with `Insert(meta) (id int64, err error)`, `List(filter) ([]Entry, error)`, `Get(id) (Entry, error)`, `SoftDelete(id) error`, `Restore(id) error`, `Purge(olderThan time.Duration) (int, error)`.
- `config.Load() (*Config, error)`, `config.Save(*Config) error`.
- `ipc.Server` (registers handlers); `ipc.Client.Call(cmd, args) (response, error)` for the CLI side.
- `hyprland.Client` with `Binds() ([]Bind, error)`, `Monitors() ([]Monitor, error)`, `Clients() ([]Window, error)`, `ActiveMonitor() (Monitor, error)`.
- `clipboard.CopyImage(path) error`.
- `editor.Edit(path) (newPath string, err error)` — spawns swappy, blocks until edited file appears.

### UX defaults (configurable in config.toml)

- Suggested first-run keybinds: `SUPER, S` → region, `SUPER SHIFT, S` → menu.
- Filename format: `screenshot_YYYY-MM-DD_HH-MM-SS.png`.
- Save dialog default folder: `~/Downloads/`.
- History root: `~/.local/share/mira/`.
- DB file: `~/.local/share/mira/history.db`.
- Trash directory: `~/.local/share/mira/.trash/`.
- Config file: `~/.config/mira/config.toml`.
- Keybind side-file written by setup: `~/.config/hypr/mira.conf`.
- Socket: `$XDG_RUNTIME_DIR/mira.sock`.
- Cursor visible in screenshots: off.
- Auto-copy on capture: on.
- Concurrent captures: reject second with mako notification.
- Retention: 30 days, swept on daemon startup and after each capture.
- Thumbnail card size: ~280×180 px, 20 px margin from screen edge.
- Floating stack max height: monitor height − 100 px (internal scroll if exceeded).
- Animation: GTK4 `Revealer` slide-in/fade-out.

### Capture flows

- **Region:** `slurp` → `grim -g <geometry>` → wl-copy → store → thumbnail card.
- **Full screen:** popup closes → 200 ms delay (so the popup-close animation isn't captured) → `grim -o <focused-monitor>` → same downstream path. (Multi-monitor picker is v2.)
- **Window:** popup closes → `slurp -r` fed with rectangles from `hyprctl clients -j` (visible windows on focused monitor only) → `grim -g <picked>` → same downstream path.

Cancellation: any selection step (`slurp`) exiting non-zero is a silent abort — no thumbnail card, no DB row, no notification.

### First-run setup

- Daemon at startup runs `hyprctl binds -j` and looks for any bind with dispatcher `exec` and arg containing `mira `. If none, the app is "unconfigured."
- Unconfigured state surfaces via: a mako notification with a clickable action that opens the setup dialog, AND the tray-menu "Configure keybindings…" item gets a "⚠" prefix.
- Setup dialog is a regular GTK4 toplevel (not layer-shell — needs keyboard input). Shows two rows (Region capture / Capture menu), each with a key recorder widget that captures modifiers + keysym via `gtk.EventControllerKey` and serializes to Hyprland's bind grammar (`SUPER, S`, `SUPER SHIFT, S`, `CTRL ALT, F12`, etc.). Defaults pre-filled from the suggested keybinds. Snippet preview at the bottom. Two action buttons: "Copy snippet" and "Write to ~/.config/hypr/mira.conf".

### Soft-delete and edit semantics

- Trash button → marks `deleted_at` in DB, moves file to `.trash/`. Recoverable in history viewer via "Show deleted" + Restore.
- Permanent purge happens during retention sweep when `deleted_at` is older than 30 days, OR when a non-deleted entry's `created_at` is older than 30 days.
- Edit button → spawns `swappy -f <path>` and watches for swappy's output file. When swappy writes the annotated PNG, mira inserts a new history row tagged `edited_from = <original_id>`. Original is preserved untouched; the new entry shows an "edited" badge in the history viewer and on its floating card.

### Floating thumbnail stack

- Single layer-shell window anchored bottom + left, overlay layer, pointer events on, keyboard interactivity off.
- Vertical box of cards; new cards prepended at the bottom (closest to corner).
- Cards stay until explicitly dismissed via ✕ on each card. ✕ removes the card from the stack but does NOT touch the underlying screenshot or history.
- If stack height exceeds `monitor.height - 100px`, the inner box is wrapped in a `gtk.ScrolledWindow` with that max height.
- Concurrent captures while a thumbnail is showing → new card appended to the stack (stack grows), not replaced.

### History viewer

- Regular GTK4 toplevel, resizable, tile-friendly.
- Grid layout (4 columns by default, reflows on resize). Each tile: preview, relative timestamp ("2h ago"), mode badge, "edited" tag if applicable.
- Header bar: date filter (All / 24h / 7d / 30d), mode filter (All / Region / Full / Window), "Show deleted" toggle, sort newest/oldest, "Open folder" button.
- Single-select with right-click context menu: Copy / Save As / Edit / Delete (or Restore if deleted).
- Double-click → `xdg-open <path>`.
- Window size and position persisted in config.toml.

### Tray

- StatusNotifierItem registered with the session bus; waybar consumes.
- Menu items: Take screenshot ▶ (Region / Full / Window), Recent ▶ (last 10), Open history…, Configure keybindings…, Quit.
- Left-click → open history viewer. Right-click → menu.
- Recent submenu items show as "<relative-time> · <mode>" (e.g. "2m ago · region"). Click → re-shows the screenshot's floating thumbnail card.
- "Configure keybindings…" prefix `⚠ ` if `hyprctl binds` shows no mira binds.

## Testing Decisions

### What makes a good test

- Tests cover **external behavior of a module**, not internals. Tests should still pass after a refactor that doesn't change the public API.
- For modules that wrap external commands, tests inject a fake command runner and assert on the commands constructed (args, env, stdin), not on stdout parsing alone.
- DB tests run against a real SQLite file in `t.TempDir()` rather than a mock — same engine as production, no surprises.

### Modules with unit tests

- **`internal/capture`** — given a fake command runner and fake `hyprland.Client`, asserts each mode constructs the right command sequence (slurp → grim, grim -o for full, slurp -r with hyprctl clients for window). Asserts cancel handling (slurp non-zero exit → no result, no error surfaced as a failure).
- **`internal/history`** — Insert/List/Get/SoftDelete/Restore/Purge against a real SQLite tempfile. Asserts retention sweep correctness (30-day boundary), soft-delete moves files to `.trash/`, restore moves them back, edit adds a new row with `edited_from` populated.
- **`internal/config`** — TOML round-trip (load → modify → save → reload), default fill-in for missing fields, error on malformed file.
- **`internal/ipc`** — server + client over a unix socket in `t.TempDir()`. Round-trip a request/response, error on closed connection, length-prefixing handled correctly.
- **`internal/hyprland`** — fake command runner returning canned `hyprctl` JSON; assert parsing of binds, monitors, clients, and detection of "no mira binds present."
- **`internal/clipboard`** — fake runner; assert `wl-copy` invocation with the right MIME type and stdin.
- **`internal/editor`** — fake `swappy` runner that writes a fake output file; assert `editor.Edit` returns the new path only after the output file exists.

### Modules without unit tests (manual testing)

- **`internal/ui/*`** — GTK rendering tests are brittle and require a display server; manual test by running the daemon and exercising the UX.
- **`internal/ui/tray`** — D-Bus integration testing requires a session bus; manual test by checking that the icon appears in waybar and menu items work.

A README "manual test plan" section documents the smoke tests for each UI surface (capture each mode, soft-delete + restore, first-run setup, recent submenu, etc.).

### Prior art

- This is a greenfield project with no codebase prior art to mirror. Tests should follow Go's stdlib idioms (`testing`, `t.TempDir()`, table-driven where appropriate). External assertion libraries (`stretchr/testify`) only when they earn their weight.

## Out of Scope

The following are explicitly deferred to v2 or later:

- **Video recording** (mp4 + gif export, stop button overlay, audio capture choices, encoding pipeline, gifski integration). This is the planned v2.
- **Multi-monitor selector** for full-screen capture mode (v1 captures the focused monitor only).
- **Settings GUI** — config is hand-edited TOML in v1.
- **Bulk multi-select** in the history viewer.
- **Drag-and-drop** from the floating thumbnail to a file manager.
- **AUR package** — distribution is `go install` + manual systemd unit installation in v1.
- **OCR / text extraction** from screenshots.
- **Recent submenu thumbnail icons** (uses text-only `<time> · <mode>` labels in v1).
- **Per-capture cursor toggle** (v1 always excludes cursor; configurable globally in config.toml).
- **Custom tray icon asset** — v1 uses a stock icon name (e.g. `applets-screenshooter`).
- **Built-in annotation editor** — v1 uses external `swappy`.

## Further Notes

- Environment was surveyed during `/code-research`: Hyprland 0.54.3, single 5K (5120×2160) monitor, all required CLIs already installed (`grim`, `slurp`, `swappy`, `wf-recorder`, `wl-copy`, `wl-paste`, `cliphist`, `ffmpeg`, `mako`, `waybar`).
- Project name etymology: **mira** = Spanish imperative "Look!" / variable star Mira ("the wonderful").
- Repository state at PRD time: empty directory at `/home/arvos/Code/screenshots`, not yet a git repo. First issue should bootstrap (git init, go.mod with module path `github.com/jcleira/mira`, .gitignore for Go, README skeleton).
- v2 candidates after images ship: video recording (mp4/gif), multi-monitor full-screen picker, optional settings GUI, drag-and-drop from floating thumbnail, AUR packaging.

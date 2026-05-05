# 11 — First-run setup

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [#3 — TOML config](./03-toml-config.md), [#10 — Tray icon (SNI) + menu + Recent](./10-tray-icon-menu-recent.md)

## What to build

The full first-run experience: detect that the user has no mira
keybinds configured, surface that fact via a notification and a
visual hint on the tray, and walk the user through configuring
keybinds with a key-recorder dialog that writes a Hyprland side-
file.

End-to-end behavior:

1. On daemon startup, run `hyprctl binds -j` (via
   `internal/hyprland.Binds()`, already implemented in slice
   [#7](./07-popup-menu-full-window.md)). Look for any bind with
   dispatcher `exec` and arg containing `mira `. If none, the app
   is "unconfigured."
2. **Notification**: when unconfigured, daemon emits a mako
   notification: "mira is installed but no keybinds are
   configured" with a clickable action "Set up keybinds". Click →
   opens the setup dialog.
3. **Tray hint**: when unconfigured, the tray "Configure
   keybindings…" menu item gets a `⚠ ` prefix (wiring slot left
   open in slice [#10](./10-tray-icon-menu-recent.md)).
4. **Setup dialog** (`mira configure`): regular GTK4 toplevel
   (not layer-shell — needs keyboard input). Two rows:
   - **Region capture** — key recorder widget, default
     `SUPER, S`.
   - **Capture menu** — key recorder widget, default
     `SUPER SHIFT, S`.
   Each recorder uses `gtk.EventControllerKey` to capture
   modifiers + keysym, and serializes to Hyprland's bind
   grammar (`SUPER, S`; `SUPER SHIFT, S`; `CTRL ALT, F12`;
   etc.).
5. **Snippet preview** at the bottom of the dialog updates live
   as the user changes recorders.
6. Two action buttons:
   - **Copy snippet** — copies the snippet to clipboard.
   - **Write to ~/.config/hypr/mira.conf** — writes the snippet
     to that path (creates parent dirs if needed).
7. Either action persists the chosen labels to
   `config.keybind_labels.region` and
   `config.keybind_labels.menu` so the tray menu (slice
   [#10](./10-tray-icon-menu-recent.md)) shows them inline.
8. After the user adds `source = ~/.config/hypr/mira.conf` to
   their main hyprland.conf and reloads Hyprland, `hyprctl
   binds -j` will show the binds → daemon is now "configured" →
   ⚠ prefix and notification disappear (re-detect on every
   start; consider a periodic re-detect for in-session reload).

The exact Hyprland snippet generated:

```
bind = SUPER, S, exec, mira capture region
bind = SUPER SHIFT, S, exec, mira menu
```

(with the modifier+key parts replaced by the user's chosen
recordings).

## Acceptance criteria

- [ ] Daemon startup detects whether any `hyprctl binds -j`
      entry has dispatcher `exec` and arg containing `mira `.
- [ ] When unconfigured: a mako notification appears with a
      "Set up keybinds" action that opens the setup dialog.
- [ ] When unconfigured: tray "Configure keybindings…" item is
      prefixed with `⚠ `.
- [ ] When configured: no notification, no ⚠ prefix.
- [ ] `mira configure` opens the setup dialog (also reachable
      via the tray menu and the notification action).
- [ ] Setup dialog has two rows with key recorders, defaults
      pre-filled (`SUPER, S` / `SUPER SHIFT, S`).
- [ ] Pressing a key combo in a recorder captures it and
      displays it in Hyprland bind grammar.
- [ ] Snippet preview updates live as recorders change.
- [ ] Copy snippet button copies the text to the clipboard.
- [ ] Write button writes the snippet to
      `~/.config/hypr/mira.conf` (creates parent dirs if
      missing); idempotent (overwrite is fine, since the file
      is mira-owned).
- [ ] Either action persists the chosen labels to `config.toml`;
      tray Take-screenshot submenu items show updated labels
      after restart.
- [ ] After the user adds `source = ~/.config/hypr/mira.conf` and
      reloads Hyprland, the next daemon start detects the binds
      and clears the warnings.

## Modules touched

- `internal/ui/setup` — new package; GTK4 toplevel dialog with
  key recorder widget.
- `internal/hyprland` — `Binds()` consumer (already implemented
  in slice [#7](./07-popup-menu-full-window.md)).
- `internal/config` — write `keybind_labels.region` /
  `keybind_labels.menu`.
- `internal/ui/tray` — switch on the unconfigured flag to add /
  remove the `⚠ ` prefix.
- `cmd/mira/configure` — new subcommand opening the dialog.

## Test prior art

UI manual. The Hyprland-bind-grammar serializer (modifiers +
keysym → `SUPER SHIFT, S`-style string) is pure logic and
should have unit tests covering common combos (single mod,
multi-mod, modifier-only-rejected, function keys).

## Out of scope

- A migration path for users who already have hand-written mira
  binds in their hyprland.conf — v1 just writes the side-file;
  the user owns whether to use it.
- Editing the binds after first setup beyond re-running this
  dialog — v1 keeps it simple.
- A GUI for any other config field — explicitly v2 per PRD §
  Out of Scope.

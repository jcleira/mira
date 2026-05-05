# 01 — Bootstrap + region capture spine

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: None — can start immediately

## What to build

The minimum viable spine: a single Go binary `mira` that, run as a
daemon, accepts a CLI subcommand from a second `mira` invocation
over a unix socket and produces a screenshot file on disk with the
image already in the clipboard.

End-to-end demo:

1. Terminal A: `mira daemon` — long-running, listens on
   `$XDG_RUNTIME_DIR/mira.sock`.
2. Terminal B: `mira capture region` — connects to the socket,
   sends a `capture-region` request.
3. Daemon shells out to `slurp` (region picker) → `grim -g
   <geometry>` (capture) → `wl-copy` (clipboard).
4. PNG written to
   `~/.local/share/mira/screenshot_YYYY-MM-DD_HH-MM-SS.png`.
5. Image is on the clipboard (paste into a chat to verify).
6. Terminal B exits 0.

If the socket is absent, the CLI prints `daemon not running; start
with: systemctl --user start mira` and exits non-zero. If `slurp`
exits non-zero (Escape pressed), the daemon silently aborts — no
file, no notification.

The repo itself does not yet exist. This issue creates it: `git
init`, `go.mod` with module path `github.com/jcleira/mira`,
`.gitignore` for Go, README skeleton, directory layout from the
PRD's module-layout section.

No DB, no UI, no config file yet — those land in later slices. The
goal is to prove that the CLI ↔ daemon ↔ external-tools pipeline
works.

## Acceptance criteria

- [ ] `git init` run in the repo root; `.gitignore` covers Go
      build artifacts, IDE files, `*.db`, `*.png`.
- [ ] `go.mod` declares module `github.com/jcleira/mira`.
- [ ] README skeleton in place (project name, one-line
      description, install placeholder, status: WIP).
- [ ] Module layout matches the PRD's Implementation Decisions §
      Module layout (empty packages OK where future slices fill
      them in).
- [ ] `mira daemon` starts, listens on
      `$XDG_RUNTIME_DIR/mira.sock`, handles SIGTERM by closing
      socket and exiting 0.
- [ ] `mira capture region` over an existing daemon: image file
      written, image on clipboard, CLI exits 0.
- [ ] Filename matches `screenshot_YYYY-MM-DD_HH-MM-SS.png`,
      written under `~/.local/share/mira/` (created if absent).
- [ ] Escape during region selection (`slurp` non-zero exit) →
      silent abort: no file, no error printed, daemon continues.
- [ ] CLI with no daemon running prints `daemon not running; start
      with: systemctl --user start mira` to stderr, exits
      non-zero.
- [ ] Unit tests for `internal/ipc` — round-trip request/response
      over a unix socket in `t.TempDir()`, length-prefix framing,
      error on closed connection.
- [ ] Unit tests for `internal/capture` — fake command runner;
      asserts `slurp` then `grim -g <geometry>` invocation, asserts
      cancel handling (slurp non-zero → no result, no error).
- [ ] Unit tests for `internal/clipboard` — fake runner; asserts
      `wl-copy` called with `--type image/png` and the file
      contents on stdin (or path arg, whichever the impl chooses
      — assert the contract that's stable).

## Modules touched

- `cmd/mira/` — cobra entry point, `daemon` and `capture`
  subcommands.
- `internal/capture` — orchestration of region capture.
- `internal/clipboard` — `wl-copy` wrapper.
- `internal/ipc` — daemon ↔ CLI protocol (length-prefixed JSON
  over unix socket).

## Test prior art

Greenfield project — no in-repo prior art. Use Go stdlib idioms:
`testing`, `t.TempDir()`, table-driven tests where it earns its
weight. Avoid `stretchr/testify` unless a specific assertion's
diff output justifies it.

For external-tool wrappers, the PRD's Testing Decisions section
mandates a fake command runner injected into the module —
`internal/capture` and `internal/clipboard` both follow this
pattern. Define the runner interface inside the module (small,
internal); production uses `os/exec`, tests use a fake.

## Out of scope

- DB / SQLite history store — slice [#2](./02-history-store-retention.md).
- TOML config — slice [#3](./03-toml-config.md). Hardcode defaults
  for now (filename format, history dir).
- Floating thumbnail card — slice [#4](./04-floating-thumbnail-card.md).
- Full-screen / window capture modes — slice [#7](./07-popup-menu-full-window.md).
- Concurrent capture rejection notification — slice [#6](./06-floating-stack-concurrent.md).
- systemd-user unit file — slice [#12](./12-systemd-readme.md).

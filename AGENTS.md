# herdr-git

A herdr plugin that opens gitui or lazygit in a herdr pane and reports what the
session changed to the agent. What it does is in [README.md](README.md), the
behavior contract in [docs/spec/](docs/spec/index.md), how it is built in
[docs/architecture/](docs/architecture/index.md), and the contributor workflow
in [CONTRIBUTING.md](CONTRIBUTING.md). Only agent-relevant gotchas live here.

## Working in this repository

- The binary is dual-mode: `HERDR_PLUGIN_ACTION_ID` set = action mode (opens the
  pane, exits), `HERDR_PLUGIN_ENTRYPOINT_ID` set = pane mode (runs the Git TUI
  on the pane tty). Same binary, dispatched in `main`. Pane mode wins when both
  are set.
- The version appears in `Cargo.toml` and `herdr-plugin.toml`; keep both in
  sync, including the root package entry in `Cargo.lock`. Before creating any
  release tag, run `make release-check TAG=v<version>` from the target commit.
  If the check fails for an explicitly approved release version, prepare a PR
  that updates all version entries and rerun the preflight after it merges;
  never create a tag that fails the check. The release workflow runs the same
  check and then runs the full CI suite via `workflow_call` before artifacts.
- Build the release binary before `herdr plugin link` testing; a linked plugin
  does not rebuild itself.
- Call back into herdr through `HERDR_BIN_PATH`, never a bare `herdr`.
- `min_herdr_version` is checked against the running herdr binary; an older
  local herdr refuses to link.
- gitui and lazygit are resolved from the first executable of each tool on
  `$PATH`, in that order — there is no override environment variable. The path
  is canonicalized to an absolute path; a canonicalization failure is a loud
  error. One installed tool opens directly, both open the picker, and none opens
  the setup popup. No minimum version is checked.
- The manifest declares `[[actions]]` (keybinding target, id `open`) and three
  `[[panes]]` running `./target/release/herdr-gitui`: `open`
  (`placement = "tab"`), `picker` (popup), and `setup` (popup). Plugin pane
  commands are argv-exec, not send-text, so there is no shell layer and no
  echoed command. The pane-open `--placement` comes from `config.toml` (default
  `tab`) and overrides the manifest value at open time; the manifest
  intentionally stays `placement = "tab"` (drift acknowledged in
  `src/adapters/herdr.rs`).
- Runtime commands may start in the plugin directory, so the action exports
  `HERDR_GITUI_DIR=<repo>` to the pane; pane mode prefers it over its own cwd
  and runs the Git TUI with `.current_dir(dir)`. `HERDR_GITUI_*` is not a
  protected `HERDR_*` key.
- Plugin panes auto-close when the pane process exits
  (`RuntimeExitAction::ClosePane`, no respawn). Success paths still call
  `plugin pane close` (best-effort); error and no-agent paths print their
  message then block on stdin via `hold_pane` before returning, otherwise the
  message vanishes.
- Session state is written under `HERDR_PLUGIN_STATE_DIR/sessions/` as
  `<pid>-<unix millis>.txt` (pid keeps same-millisecond sessions
  collision-safe); pane start prunes kept `.txt` files older than 7 days,
  best-effort with logged warnings. It is written only when a summary exists (rc
  0 with a non-empty summary, or rc ≠ 0 with a summary); removed on successful
  delivery; kept when delivery is skipped (no agent caller, or delivery failed)
  or when the Git TUI fails. On a clean no-change exit and on the killed/signal
  path, no file is written in the first place.
- The delivered agent prompt is capped at 64 KiB (UTF-8 boundary) with a
  `(output truncated; full summary kept at <path>)` note; unreadable summaries
  are a hard error when the Git TUI exited non-zero (file kept).
- Git snapshots are strictly read-only — the plugin never mutates the index or
  tree. It only compares before/after state.
- The summary rules are heuristic: amend vs. rebase is indistinguishable (both
  produce "amended or rebased branch"); pushes are detected only via ahead-count
  decrease with an upstream (a push from another clone is invisible); staging
  deltas are counts, not file names.
- herdr CLI calls (`tab`, `pane`, `agent`) have no timeout in plugin API v1, so
  a hung herdr daemon blocks the action.
- The integration suite in `tests/e2e.rs` is hermetic: a stub `herdr` shell
  script logs its argv and returns canned JSON, a stub `gitui` runs
  `$GITUI_SCRIPT` (it mutates the test repository between snapshots) and exits
  `$GITUI_RC`; stdin is null so holds return at once. Extend it there, never
  against a live herdr.
- herdr validates `min_herdr_version` against the running binary; linking with
  an older herdr is refused.
- `docs/spec/` is the behavior contract: record a behavior change in the spec in
  the same change as the code, and keep each requirement backed by a test;
  `make spec-check` fails when a file violates the format.

## Checks

- Run `make check` before reporting a change as verified; CI runs the same
  commands without make. It runs `make lint`, `make format-check`,
  `make spec-check`, `make test`, and `make build`; see the Checks section of
  [.github/workflows/ci.yml](.github/workflows/ci.yml).
- `make format` rewrites every Markdown file; prose is hard-wrapped at 80
  columns.

## Git boundaries

- Never push directly to `master` and never merge a PR yourself: every change
  goes through a branch and a PR the maintainer merges.
- The release version is the maintainer's call: never pick, bump, or assume a
  version, and never create or push a tag on your own — ask which version is
  being released first.

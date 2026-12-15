# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.3] - 2026-12-15

### Changed

- Updated `serde_json` to 1.0.157 in the cargo group.

## [0.3.2] - 2026-12-13

### Added

- An architecture document under `docs/architecture/` and five decision records
  under `docs/adr/`.
- A runbook under `docs/runbook/`.

### Changed

- Brought the seven repository artifacts to the `artifacts` skill format.
- Replaced OpenSpec with behavior specifications under `docs/spec/`.
- Moved the development loop from `docs/development.md` into `CONTRIBUTING.md`.
- Dated the release headings of this changelog.

### Removed

- `docs/how-it-works.md`, `docs/development.md`, and `docs/troubleshooting.md`;
  their content lives in the architecture document, `CONTRIBUTING.md`, and the
  runbook.
- The `openspec/` directory.

## [0.3.1] - 2026-12-05

### Changed

- Update the TOML dependency to 1.2.3.

## [0.3.0] - 2026-10-21

### Added

- Support gitui and lazygit: open the only installed tool directly, choose and
  remember a preference when both are installed, and show installation links
  when neither is available.
- Add a README comparison of herdr-git, gitui, and lazygit.

### Changed

- Rename the action from `alexeyco.gitui.open` to `alexeyco.git.open`; existing
  keybindings and scripts must be updated manually.
- Replace the picker with a borderless 24×6 interface with blank rows around the
  tool list, reverse-video highlighting, and no help line.
- Refactor the Rust implementation into adapter and feature modules while
  preserving plugin behavior.

## [0.2.0] - 2026-10-17

### Added

- `config.toml` settings with flat keys controlling where the gitui pane opens:
  `placement` (`tab` default, `split`, `overlay`, `zoomed`, `popup`),
  `direction` (`right` default, `down`, `auto`; applied only to `split`), and
  popup size keys `width`/`height` (a positive integer of terminal cells or an
  `"N%"` string; applied only to `popup`).
- Config-directory resolution: `HERDR_PLUGIN_CONFIG_DIR` when set, otherwise a
  guarded `herdr plugin config-dir alexeyco.gitui` callback; when neither yields
  a directory the action continues with defaults and a warning visible via
  `herdr plugin log list`.
- Degradation policy: a missing file means defaults silently; corrupt TOML, an
  unreadable file, or an invalid value degrades per key with a warning; unknown
  keys warn without failing the action. Settings are read once per action
  launch.
- `split` and `zoomed` panes target the caller pane (`--target-pane`);
  `--workspace` is passed only for `tab`; a `split`/`zoomed` placement with no
  resolvable caller pane falls back to `tab` with a warning.
- `popup` placement: a centered session-modal gitui window that leaves the tiled
  layout untouched, sized by `width`/`height` (herdr default half-size when
  unset), with no pane-close calls at teardown and summary delivery unchanged.

## [0.1.0] - 2026-10-13

### Added

- `alexeyco.gitui.open` action that opens gitui in a new herdr tab rooted at the
  repository, straight into the TUI (the pane process execs gitui directly, with
  no shell layer and no echoed command).
- Read-only before/after git snapshots taken around the gitui session (branch,
  HEAD, upstream, ahead count, staged/unstaged/untracked counts). The probes
  never write the git index or tree.
- English session summary delivered to the agent in the focused pane: created
  commits (up to 10, with short hash and subject), amend/rebase detection, reset
  detection, branch switch (including detached HEAD), push via ahead-count
  decrease, and staging deltas (increase in staged, unstaged, or untracked file
  counts). Nothing is sent when nothing changed.
- Session state kept as `<pid>-<millis>.txt` under
  `HERDR_PLUGIN_STATE_DIR/sessions/`, written only when a summary exists,
  removed on successful delivery, and pruned after 7 days. Delivered prompts
  capped at 64 KiB on a UTF-8 boundary.
- gitui resolved from the first executable `gitui` on `PATH`, canonicalized to
  an absolute path, with an install hint when not found. No minimum version is
  enforced.
- Release binaries for Linux (`x86_64`, `aarch64`) and macOS (`x86_64`,
  `aarch64`), built by a release pipeline that runs the full CI suite before
  publishing. The macOS binaries are unsigned.
- Documentation: README, the behavioral spec in `docs/how-it-works.md`, a
  development guide, a contributing guide, and a security policy.

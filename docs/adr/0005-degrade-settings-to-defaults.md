# Degrade settings to defaults

## Context

The plugin reads four layout keys from `config.toml` in its config directory:
`placement`, `direction`, `width`, and `height`. The file is the user's, and a
typo in it must not keep the user from their TUI.

## Decision

Settings never fail the action. A missing file is silent defaults; unreadable or
invalid TOML applies all defaults with one warning; an unknown key warns and is
ignored; an invalid value falls back to that key's default with a warning while
the other keys keep theirs. The same rule covers the config directory itself:
when neither `HERDR_PLUGIN_CONFIG_DIR` nor the `plugin config-dir` callback
yields one, the defaults apply with a warning.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/settings.rs` and the Pane
settings specification.

## Consequences

- The action always opens a pane when herdr and a TUI are available.
- A misconfigured layout is visible only as a warning line in the plugin log;
  the user may not notice the fallback.
- The file is read once per action launch, so an edit applies to the next
  launch, never to a running session.

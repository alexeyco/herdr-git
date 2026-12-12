# Run as one binary in two roles

## Context

herdr invokes a plugin in two ways: as an action it starts once, and as the
command of a pane it starts every time the pane opens. Both roles need the same
table of Git TUIs, the same herdr callbacks, and the same error contract.

## Decision

Ship one executable. The manifest's action and pane commands point at the same
binary, and `main` selects the role from the entry-point variables:
`HERDR_PLUGIN_ENTRYPOINT_ID` names the pane entrypoint, otherwise a set
`HERDR_PLUGIN_ACTION_ID` selects the action, otherwise the run is outside herdr.

## Status

Accepted. Reconstructed on 2026-12-12 from `herdr-plugin.toml`, `src/main.rs`,
and the Mode dispatch specification; no record of the original discussion
exists.

## Consequences

- One build artifact, one error contract, one tool table.
- The role is implicit in the environment: a run outside herdr can only fail
  with `invoked outside herdr plugin context`.
- A new pane entrypoint is a new match arm in `main`, not a new binary.
- A blank entry-point variable counts as unset, so the dispatch cannot be forced
  with an empty value.

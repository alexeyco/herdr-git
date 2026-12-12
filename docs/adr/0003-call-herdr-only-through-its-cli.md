# Call herdr only through its CLI

## Context

The plugin depends on herdr for pane management, the config directory lookup,
tab focus, and delivering the summary to an agent. Plugin API v1 documents the
herdr CLI as the plugin's surface and sets `HERDR_BIN_PATH` for it.

## Decision

Every interaction with herdr is a CLI invocation of the binary at
`HERDR_BIN_PATH`, through one exec helper that treats a missing or blank path as
a contract error. The single exception is closing the picker popup, which API v1
offers only as a socket method; it is sent once, over the Unix socket at
`HERDR_SOCKET_PATH`, by the same adapter. No other socket call exists.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/adapters/herdr.rs` and the Pane
launch specification.

## Consequences

- A herdr CLI subcommand is usable the day herdr ships it; no protocol is
  re-implemented.
- The CLI calls have no timeout: a hung daemon blocks the action or the pane.
- A plugin run outside herdr fails early with a named contract error instead of
  falling back to a bare `herdr` on `PATH`.
- Closing the picker popup needs a Unix socket, which is one reason the plugin
  ships for Linux and macOS only.

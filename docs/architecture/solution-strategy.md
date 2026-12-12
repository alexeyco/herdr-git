# 4. Solution Strategy

Five decisions shape the plugin. Each one names the alternative it beat and
serves a goal of [Introduction and Goals](introduction-and-goals.md); the full
record is in [Architectural Decisions](architectural-decisions.md).

## One binary, two roles

The same executable runs the action and the pane processes; the entry-point
variables select the role. The alternative, separate action and pane executables
in the manifest, was rejected because both roles share the tool table, the herdr
adapter, and the error contract. Decision:
[ADR 0001](../adr/0001-run-as-one-binary-in-two-roles.md). Serves: every gate is
one command.

## Infer the session from read-only snapshots

The plugin takes a git snapshot before the TUI starts and one after it exits,
and derives the summary by comparing them. Intercepting the TUI's output or
wrapping git was rejected: read-only probes keep the plugin independent of TUI
versions and make mutation impossible by construction. The price is a heuristic
summary — amend and rebase look the same, a push from another clone is
invisible. Decision:
[ADR 0002](../adr/0002-infer-the-session-from-readonly-snapshots.md). Serves:
the repository is never mutated.

## Talk to herdr only through its CLI

Every interaction with the host is a herdr CLI invocation through
`HERDR_BIN_PATH`. The one exception is closing the picker popup, which plugin
API v1 offers only as a socket method: the herdr adapter sends `popup.close`
over the Unix socket at `HERDR_SOCKET_PATH`, and nothing else in the plugin
opens that socket. A socket client for pane management was rejected as
undocumented in plugin API v1. The price is that the CLI calls carry no timeout.
Decision: [ADR 0003](../adr/0003-call-herdr-only-through-its-cli.md).

## Workflows behind ports, adapters around them

The workflows under `src/features/` never spawn a process, call herdr, touch the
terminal, or write a session file; they depend on port traits, and
`src/adapters/` implements them. Calling `std::process` and the filesystem
directly was rejected because it left nothing to substitute in a test. Decision:
[ADR 0004](../adr/0004-isolate-workflows-from-adapters-behind-ports.md). Serves:
verification needs no herdr.

## Settings degrade, never fail

A missing, unreadable, or invalid `config.toml` produces defaults and one
warning on stderr; the action still opens a pane. Rejecting the launch on a bad
file was rejected because a layout preference must not keep the user from the
TUI. Decision: [ADR 0005](../adr/0005-degrade-settings-to-defaults.md). Serves:
a failing or silent session never flash-closes.

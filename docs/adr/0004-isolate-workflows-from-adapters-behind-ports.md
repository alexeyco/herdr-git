# Isolate workflows from adapters behind ports

## Context

The workflows decide what happens; git, herdr, child processes, the terminal,
and the session files are what they need. Tests of the workflows must run
without a herdr daemon, without a real TUI, and without touching the user's
state directory.

## Decision

Workflows under `src/features/` never spawn a process, call herdr, control the
terminal, or write a session file. They depend on port traits declared next to
them — `Herdr`, `Preferences`, `Git`, `GitQueries`, `TuiProcess`,
`StateFilesystem`, `Clock`, `Terminal` — and `src/adapters/` implements those
ports against the real systems.

## Status

Accepted. Reconstructed on 2026-12-12 from the port traits in
`src/features/action/ports.rs`, `src/features/session/ports.rs`, and
`src/features/picker.rs`.

## Consequences

- 130 unit tests run in a fraction of a second with substituted ports, and 43
  end-to-end cases run against stub `herdr` and `gitui` scripts.
- Every external interaction has one home, so a protocol change is an adapter
  change.
- A workflow that needs a new external interaction must add a port first: more
  code per interaction, in exchange for a seam every test can use.

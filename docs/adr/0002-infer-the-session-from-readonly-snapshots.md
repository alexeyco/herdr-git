# Infer the session from read-only snapshots

## Context

The agent needs to know what changed while the user worked in gitui or lazygit.
Neither TUI reports its session in a machine-readable form, and the plugin must
not modify the repository it reports on.

## Decision

Take a git snapshot before the TUI starts and one after it exits, and derive the
summary by comparing the two: branch switch, created commits, merges, reset or
amend, a push inferred from a lower ahead count, and increases in staged,
unstaged, and untracked counts. Every probe is read-only and runs with the
working directory set to the repository.

## Status

Accepted. Reconstructed on 2026-12-12 from
`src/features/session/summary_engine.rs`, `src/adapters/git.rs`, and the Session
summary specification.

## Consequences

- The plugin cannot mutate the repository, and it survives TUI version changes
  because it reads git, not the TUI.
- Amend and rebase produce the same git state and read as one outcome.
- A push from another clone, or one that leaves the local ahead count unchanged,
  is invisible.
- Staging decreases are not reported, and counts never name files.
- A failed probe omits its line instead of failing the session.

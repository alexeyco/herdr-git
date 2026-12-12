# 8. Crosscutting Concepts

Rules that hold across every workflow. Each entry says where the rule is
enforced; a reviewer can cite the line.

- **Error contract** — every failure is one line on stderr prefixed
  `herdr-gitui: `, exit code 1, and in pane mode a hold that reads one line from
  stdin. Enforced in `src/main.rs`; specified in
  [Mode dispatch](../spec/mode-dispatch.md).
- **Best-effort side effects** — closing the pane, focusing the caller tab,
  pruning old session files, and saving the last choice never change the
  outcome: a failure logs `herdr-gitui: warning: …` and the workflow continues.
  Enforced in `src/features/session/teardown.rs` and `src/adapters/state.rs`.
- **One guarded path to herdr** — every CLI callback runs through one exec
  helper in `src/adapters/herdr.rs` that requires a non-blank `HERDR_BIN_PATH`;
  the workflows see only the `Herdr` ports. The picker popup close is the single
  socket call, implemented next to that helper.
- **Read-only git** — the only git invocations are the eight snapshot probes and
  the summary queries, all with the working directory set to the repository and
  none writing. Enforced in `src/adapters/git.rs`; the session reaches it
  through the `Git` and `GitQueries` ports.
- **Degrading inputs** — a bad `config.toml`, a failed probe, or a missing
  preference yields defaults and one warning; only a missing herdr context is
  fatal. Enforced in `src/settings.rs` and `src/adapters/git.rs`; decided in
  [ADR 0005](../adr/0005-degrade-settings-to-defaults.md).
- **The environment is the action-to-pane channel** — the pane never reads the
  context JSON; the action passes the directory, the tool, and the caller as
  `--env` pairs. The one exception is the popup picker's selection file, whose
  path the action passes the same way. Enforced by what `src/features/session/`
  reads; `src/features/picker_entry.rs` reads `HERDR_GIT_SELECTION_FILE`.
- **Bounded text** — the delivered prompt is capped at 65 536 bytes on a UTF-8
  boundary with a note naming the kept file; herdr stderr quoted in an error is
  cut at 200 characters. Enforced in `src/features/session/delivery.rs` and
  `src/adapters/herdr.rs`.
- **Tests substitute the ports** — a workflow test never spawns a process or
  touches a terminal; integration cases use stub `herdr` and `gitui` scripts and
  real temporary repositories. Enforced by the port traits and the `mockall` and
  `tempfile` dev-dependencies; see `tests/e2e.rs`.

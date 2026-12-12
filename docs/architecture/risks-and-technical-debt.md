# 11. Risks & Technical Debt

Known problems, most consequential first. Every entry carries a decision and an
owner.

- **Herdr CLI calls have no timeout** — impact: a hung herdr daemon blocks the
  action or the pane forever; likelihood: low. No mitigation exists in plugin
  API v1; decision: accepted; owner: maintainer. Source: `src/adapters/herdr.rs`
  and [Agent delivery](../spec/agent-delivery.md).
- **The summary is heuristic** — impact: amend and rebase read alike, a push
  from another clone or one that leaves the ahead count unchanged is invisible,
  staging decreases are unreported; likelihood: certain. Decision: accepted, the
  price of [ADR 0002](../adr/0002-infer-the-session-from-readonly-snapshots.md);
  the limits are written into [Session summary](../spec/session-summary.md);
  owner: maintainer.
- **Binary and crate keep the old name** — `herdr-gitui` in `Cargo.toml`, in the
  manifest's pane commands, and in the repository URL, while the plugin is
  `herdr-git`; impact: confusion and dead links for readers; likelihood:
  ongoing. Decision: accepted, nothing planned — a rename touches `Cargo.toml`,
  `herdr-plugin.toml`, CI, and the release workflow at once; owner: maintainer.
- **Popup reply shape verified on one herdr version** — the bare `ok` reply of a
  popup open was verified live on herdr 0.9.5 only; impact: a different reply on
  another version fails the open; likelihood: low. Decision: accepted; the
  pane-open error path reports it; owner: maintainer.
- **Dependence on TUI exit behaviour** — the pane lifecycle assumes both TUIs
  inherit the tty and exit on their quit key; impact: a TUI that detaches leaves
  the pane waiting; likelihood: low. Decision: accepted; the user installs and
  replaces the TUIs, the plugin never does; owner: maintainer.

# Behavior specification

What `herdr-git` does, as observable scenarios: how herdr invokes it, how it
launches gitui or lazygit, and what it reports back to the agent. Terms are in
the [glossary](../glossary.md).

## Capabilities

- [Agent delivery](agent-delivery.md) — delivers the session summary to the
  caller's agent pane as a capped prompt
- [Git snapshot](git-snapshot.md) — read-only before and after snapshots of the
  repository state
- [gitui and lazygit integration](gitui-integration.md) — resolves and launches
  the gitui or lazygit binary in the repository directory
- [Mode dispatch](mode-dispatch.md) — selects action or pane mode from the
  entry-point environment and holds a failing pane open
- [Pane launch](pane-launch.md) — opens the session pane or a popup through
  herdr from the plugin context
- [Pane settings](pane-settings.md) — reads `placement`, `direction`, and popup
  size from config.toml with forgiving defaults
- [Plugin comparison](plugin-comparison.md) — README comparison of Herdr Git
  plugins and its monthly freshness check
- [Session outcomes](session-outcomes.md) — maps the tool's exit to one of five
  outcomes and owns the session files
- [Session summary](session-summary.md) — describes what changed between two
  snapshots as short, heuristic lines
- [Tool selection](tool-selection.md) — picks the installed Git TUI, remembering
  the last explicit choice

## Out of Scope

- Installing, configuring, or version-checking `gitui` or `lazygit`.
- Mutating the repository: every git command the plugin runs itself is
  read-only.
- Binary overrides for the tools.
- Reading session summary files after writing them.
- Internal module boundaries and refactoring history: how the plugin's code is
  organized is described in the
  [Building Block View](../architecture/building-block-view.md), not contracted
  here.

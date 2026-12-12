# 1. Introduction & Goals

`herdr-git` is a plugin for the herdr terminal workspace. It opens the user's
Git TUI, `gitui` or `lazygit`, on the repository of the focused pane and, when
the TUI closes, tells the agent in that pane what the session changed: commits,
pushes, branch switches, staging. The plugin is one Rust binary with two roles:
the action that herdr invokes, and the pane process that runs the TUI and
reports back. It is agent-agnostic: the summary goes through herdr's agent
prompt, so every agent herdr supports receives it.

## Quality goals

- **The repository is never mutated by the plugin** — every git command it runs
  is read-only; checked by reading `src/adapters/git.rs`, which holds all git
  invocations, and by the end-to-end suite, which runs them on real temporary
  repositories.
- **A failing or silent session never flash-closes** — every pane-mode error and
  the no-agent path hold the pane until Enter; checked by the hold cases in
  `tests/e2e.rs`.
- **Delivered text is bounded** — the prompt is capped at 65 536 bytes on a
  UTF-8 boundary; checked by the session unit tests.
- **Verification needs no herdr** — 43 end-to-end cases run against stub `herdr`
  and `gitui` scripts; checked by `make check`.
- **Every gate is one command** — `make check` runs lint, the Markdown and spec
  format checks, the tests, and the build; CI runs the same commands.

## Primary actors

- **User** — invokes the action from a pane inside a Git working tree, works in
  the TUI, presses Enter to release a held message, cancels a session by closing
  the tab.
- **herdr** — the host that starts the action and the pane processes, passes the
  plugin context, and serves every callback through its CLI.
- **Agent pane** — the pane that invoked the action; its agent receives the
  session summary.

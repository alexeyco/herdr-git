# Glossary

Terms used across the herdr-git documentation.

- **Action mode** — the role of the binary when herdr invokes the plugin's
  `open` action; it opens a pane and exits.
- **Caller agent** — the agent of the pane that invoked the action; it receives
  the session summary when present.
- **Caller pane** — the pane that invoked the action; it is the delivery target.
- **herdr** — the host that starts the plugin as an action or as a pane and
  whose CLI the plugin calls back through `HERDR_BIN_PATH`.
- **Hold** — the pane-mode pause that prints `herdr-gitui: press Enter to close`
  and reads one line from stdin so a message stays readable.
- **Outcome** — one of the five results of a finished tool session: Killed,
  Failed, NoChanges, NoAgent, or Deliver.
- **Pane mode** — the role of the binary as the command of the plugin pane; it
  runs the session and maps it to an outcome.
- **Popup** — a plugin pane opened with `popup` placement that shows the picker
  or the setup guidance and closes when its process exits.
- **Session** — one run of the selected tool inside the plugin pane, bracketed
  by two snapshots.
- **Session file** — the kept text of a session summary under
  `<state-dir>/sessions/`.
- **Snapshot** — the read-only set of repository fields captured before and
  after a session.
- **Tab session** — a session whose pane opens with a placement other than
  `popup`, so it has pane teardown and tab focus.
- **Tool** — one of the supported Git TUIs, `gitui` or `lazygit`.

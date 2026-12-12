# 6. Common Failures

Symptom, diagnosis, and action for every failure the plugin reports. The action
prints its own stderr to the herdr plugin log:

```sh
herdr plugin log list --plugin alexeyco.git
```

A pane's output stays in the pane, and the error and no-agent paths hold the
pane open until Enter so it can be read. There is no incident history to rank by
yet; the order below follows how often each path is reached in normal use.
Sources: the failure paths of the code and the scenarios of the
[specification](../spec/index.md).

- **Quit the TUI and nothing reached the agent** — symptom: the pane closed with
  `herdr-gitui: no repository changes detected`; diagnosis: none needed; action:
  nothing is broken, the session changed nothing the plugin observes — commit,
  switch branch, push, or stage files and quit again; escalation: none.
- **The setup popup opens instead of a TUI** — symptom: a popup with install
  guidance; diagnosis: `command -v gitui lazygit` prints neither path; action:
  install [gitui](https://github.com/gitui-org/gitui) or
  [lazygit](https://github.com/jesseduffield/lazygit) and make sure its
  executable is on the `PATH` herdr starts the action with, then invoke the
  action again; escalation: none.
- **`no directory in plugin context`** — symptom: the action exits 1 with that
  line in the plugin log; diagnosis: the same log command; action: invoke the
  action from a pane inside a herdr workspace, for example through the
  keybinding, not from a bare shell; escalation: none.
- **`invoked outside herdr plugin context`** — symptom: the binary exits 1 with
  that line when run by hand; diagnosis: `echo "$HERDR_PLUGIN_ACTION_ID"` prints
  nothing; action: invoke the action through herdr; escalation: none.
- **The TUI fails to start or exits with an error** — symptom: the pane prints
  `herdr-gitui: starting <tool> in <dir>`, then the error, and waits for Enter;
  diagnosis: run `gitui` or `lazygit` by hand in that directory; action: fix the
  tool's installation and invoke the action again; a summary that existed is
  kept in the sessions directory; escalation: the tool's project, not this
  plugin.
- **`no agent in focused pane; summary kept at <path>` or
  `failed to send session summary to agent pane <target>: <cause>; summary kept at <path>`**
  — symptom: the pane holds on that line; diagnosis: `cat <path>` shows the kept
  summary; action: focus a pane with an agent and invoke the action again — the
  kept file is never re-sent and is pruned after 7 days; when the line says the
  delivery failed, check that herdr itself answers with `herdr --version`;
  escalation: the maintainer, with the path and the plugin log.
- **`herdr did not provide HERDR_BIN_PATH (plugin API v1 contract)`** — symptom:
  the process exits 1 with that line; diagnosis: `echo "$HERDR_BIN_PATH"` prints
  nothing; action: run the plugin through herdr and check the herdr
  installation; escalation: the maintainer.
- **The action appears hung** — symptom: no pane opens and the action does not
  return; diagnosis: the plugin log shows how far the action got — herdr CLI
  calls carry no timeout, so a hung herdr daemon blocks it; action: restart
  herdr; a hung pane session is cancelled by closing its tab and delivers
  nothing; escalation: the herdr project, with the server log.

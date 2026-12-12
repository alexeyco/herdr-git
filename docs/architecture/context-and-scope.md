# 3. Context & Scope

`herdr-git` is one box with six boundaries. The diagram shows the business
context (who the plugin works for and what it works on) and the technical
context (what carries the work).

```mermaid
flowchart LR
  subgraph domain[Business context]
    User([User])
    Agent[Agent pane]
    TUI[gitui or lazygit]
    Repo[(Git working tree)]
  end
  subgraph infra[Technical context]
    herdr[herdr host and CLI]
    Config[config.toml in the plugin config directory]
  end
  Plugin[herdr-git plugin]
  User -->|invokes the action and releases held messages| Plugin
  herdr -->|starts the action and the pane processes| Plugin
  Plugin -->|CLI callbacks through HERDR_BIN_PATH| herdr
  herdr -->|agent prompt addressed to the caller pane| Agent
  Plugin -->|spawns and waits for the exit status| TUI
  TUI -->|commits, pushes, staging| Repo
  Plugin -->|eight read-only git probes| Repo
  Plugin -->|reads four keys| Config
```

## Business context

- **User** — invokes `alexeyco.git.open` from a pane inside a repository, works
  in the TUI, presses Enter when a message is held, cancels by closing the tab.
- **Agent pane** — receives `herdr agent prompt` with the session summary; the
  plugin never inspects which agent runs there.
- **gitui or lazygit** — the TUI the pane process spawns without arguments in
  the repository directory; its exit status decides the session outcome.
- **Git working tree** — read before and after the session by eight read-only
  probes; the plugin writes nothing to it.

## Technical context

- **herdr** — starts the action with the entry-point variables and the context
  JSON, starts the pane processes with `--cwd` and `--env` pairs, answers the
  CLI callbacks (`plugin pane open`, `plugin pane close`, `plugin config-dir`,
  `tab focus`, `tab close`, `agent prompt`), and closes the picker popup over
  its Unix socket.
- **config.toml** — the user's four placement keys in the plugin config
  directory; read once per action launch, never written by the plugin.

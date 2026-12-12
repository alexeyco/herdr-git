# 5. Building Block View

`herdr-git` is one box between the user, herdr, the agent pane, the TUI, the
repository, and `config.toml` (see [Context and Scope](context-and-scope.md)).
Inside, it is one deployable unit with one owned datastore.

## Container diagram

The diagram shows what runs and what the plugin owns.

```mermaid
flowchart TB
  herdr[herdr] -->|spawns the action and the pane processes| Binary["herdr-gitui binary (Rust)"]
  Binary -->|CLI callbacks through HERDR_BIN_PATH| herdr
  Binary -->|writes, prunes, reads back nothing| Sessions[(Sessions directory - plain files)]
  Binary -->|spawns and waits| TUI[gitui or lazygit]
  Binary -->|read-only probes| Repo[(Git working tree)]
  Binary -->|reads four keys| Config[config.toml]
```

The container is the `herdr-gitui` binary, built by
`cargo build --release --locked` from the installed plugin root; the manifest's
`command` arrays point at `./target/release/herdr-gitui`. For development,
`herdr plugin link` registers a checkout whose binary is already built. There is
no second environment: a released plugin and a linked checkout run the same
binary, so §7 has nothing to add.

The sessions directory, `HERDR_PLUGIN_STATE_DIR/sessions/`, is the one owned
datastore: one `<pid>-<unix millis>.txt` file per session that produced a
summary, plus the `last-tool` preference one level up. Files are written before
delivery, removed after a successful delivery, and pruned when 7 days old.

## Component diagram

The binary's internal structure carries meaning — the workflows are isolated
from the outside world — so it gets a level-3 diagram.

```mermaid
flowchart TB
  main["main: role dispatch and error contract"] --> Action[action workflow]
  main --> Session[session workflow]
  main --> Picker["picker and picker entry"]
  main --> Setup[setup dialog]
  Settings[settings loader] --> Action
  Action --> Adapters
  Session --> Adapters
  Picker --> Adapters
  Setup --> Adapters
  Adapters["adapters: git, herdr, process, state, terminal"]
```

- **main** (`src/main.rs`) reads the entry-point variables, selects the role and
  the entrypoint, and owns the error contract: one `herdr-gitui: `-prefixed line
  on stderr, exit code 1, and a hold in pane mode.
- **action workflow** (`src/features/action/`) resolves the directory and the
  caller from the context JSON, routes to the setup popup, the picker, or the
  single installed tool, and opens the session pane. It is the only reader of
  settings.
- **session workflow** (`src/features/session/`) runs the pane: snapshots, the
  TUI child, the summary, the outcome, the delivery, and the teardown.
- **picker and picker entry** (`src/features/picker.rs`,
  `src/features/picker_entry.rs`) draw the compact popup, save the choice, and
  hand the selection to the action or open the session pane themselves.
- **setup dialog** (`src/features/setup.rs`) shows install guidance when no TUI
  is installed; it has no selection.
- **settings loader** (`src/settings.rs`) parses the four keys with the
  forgiving rules of [Pane settings](../spec/pane-settings.md).
- **adapters** (`src/adapters/`) are the only code that touches an external
  system: `git.rs` runs the probes, `herdr.rs` wraps the CLI callbacks,
  `process.rs` spawns the TUI, `state.rs` owns the preference and the session
  files, `terminal.rs` drives the popup terminals. The workflows reach them only
  through the port traits declared next to the workflows.

Every edge from a workflow to the adapters is a port: `Herdr` and `Preferences`
for the action, `Git`, `GitQueries`, `TuiProcess`, `Herdr`, `StateFilesystem`,
and `Clock` for the session, `Terminal` for the picker. Tests substitute them,
which is how the end-to-end suite runs without a herdr daemon.

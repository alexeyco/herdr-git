# 2. Constraints

Rules and limits that narrow the solution space. Hard means a violation blocks
shipping; soft means a deviation needs a decision recorded in
[Architectural Decisions](architectural-decisions.md).

## Technical

- **Rust 1.96.1 or newer, edition 2024** — hard. Source: `rust-version` and
  `edition` in `Cargo.toml`.
- **Runtime platforms are Linux and macOS** — hard. Source: `platforms` in
  `herdr-plugin.toml`; the CI matrix runs `ubuntu-latest` and `macos-latest`.
- **herdr 0.9.0 or newer** — hard. Source: `min_herdr_version` in
  `herdr-plugin.toml`; herdr validates it against the running binary.
- **Plugin API v1 shapes every interaction** — hard. Source: the
  [herdr plugin docs](https://herdr.dev/docs/plugins/) and the contracts in
  [Mode dispatch](../spec/mode-dispatch.md) and
  [Pane launch](../spec/pane-launch.md):
  - the entry-point variables `HERDR_PLUGIN_ENTRYPOINT_ID` and
    `HERDR_PLUGIN_ACTION_ID` select the role; the plugin context arrives as JSON
    in `HERDR_PLUGIN_CONTEXT_JSON`;
  - every callback is a CLI call through the binary at `HERDR_BIN_PATH`; the CLI
    calls have no timeout;
  - closing the picker popup exists only as a socket method over the Unix socket
    at `HERDR_SOCKET_PATH`;
  - `--env` cannot override herdr-managed `HERDR_*` variables, so the plugin's
    own variables keep their `HERDR_GITUI_*` names;
  - pane commands are argv arrays that herdr spawns directly; there is no shell.
    Source: `command` in `herdr-plugin.toml`.
- **The TUIs belong to the user** — hard. `gitui` and `lazygit` are found on
  `PATH`, never installed or version-checked by the plugin. Source:
  [gitui and lazygit integration](../spec/gitui-integration.md).
- **Popup reply carries no pane id** — hard. A `popup` open answers with a bare
  `ok` result, verified live on herdr 0.9.5. Source:
  [Pane launch](../spec/pane-launch.md).

## Organizational

- **Messages and documentation in English** — hard for user-visible copy.
  Source: [Mode dispatch](../spec/mode-dispatch.md).
- **Settings are four flat keys** — soft. `placement`, `direction`, `width`, and
  `height` in `config.toml`; no other configuration exists. Source:
  [Pane settings](../spec/pane-settings.md) and
  [ADR 0005](../adr/0005-degrade-settings-to-defaults.md).
- **Binary and crate keep the old name** — hard until a coordinated rename. The
  package is `herdr-gitui` and the manifest's pane commands run
  `./target/release/herdr-gitui`, while the plugin is `herdr-git`. Source:
  `name` in `Cargo.toml`, `command` in `herdr-plugin.toml`; listed in
  [Risks and Technical Debt](risks-and-technical-debt.md).

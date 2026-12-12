# Contributing

## Proposing a change

1. Open an issue first for behavior changes (bug report or proposal templates).
2. Keep PRs focused; the PR template has a checklist.
3. For behavior changes, run the manual smoke test in the section below.

## Branch naming

Use `type/<kebab-desc>` for branch names, with a type of `feat`, `fix`, `docs`,
`refactor`, `test`, or `chore`.

## Commit messages

Write the subject in the past tense with no conventional prefix, for example
`Added the lazygit support`. Keep the subject under 72 characters and write no
description body. No AI co-author trailers.

## Validation

Run `make check` before pushing; CI runs the same commands without make (see
[ci.yml](.github/workflows/ci.yml)). It runs `make lint` (`cargo fmt --check`
and clippy), `make format-check`, `make spec-check`, `make test`, and
`make build`. `cargo test --locked` runs the unit tests plus the integration
suite in `tests/`; the integration tests drive the real binary with stub `herdr`
and `gitui` shell scripts against real git repositories, so they need no network
and no herdr install. Format Markdown with `make format`; CI enforces the
formatting check with `prettier@3.9.6`, while `make format-check` runs the
Prettier CLI (3.x) from `PATH` with the settings from `.prettierrc`.

## Setup

- Install [rustup](https://rustup.rs); the pinned toolchain comes from
  `rust-toolchain.toml` on first build.
- herdr >= 0.9.0 for linking and testing.
- [gitui](https://github.com/gitui-org/gitui),
  [lazygit](https://github.com/jesseduffield/lazygit), or both on `PATH` for
  exercising the session flow.
- Link the checkout after the first build: `make build`, then
  `herdr plugin link .`. The manifest's pane commands run
  `./target/release/herdr-gitui`, and `plugin link` runs no build, so rebuild
  after every source change. Unlink with `herdr plugin unlink alexeyco.git`.
- The action calls back into herdr through `HERDR_BIN_PATH`, which herdr sets,
  so a linked plugin works without `herdr` on `PATH`.

## Manual smoke test

```sh
make build
herdr plugin link .
herdr plugin list
herdr plugin action invoke alexeyco.git.open
herdr plugin log list --plugin alexeyco.git
```

1. Bind the action in `~/.config/herdr/config.toml`:

   ```toml
   [[keys.command]]
   key = "prefix+shift+g"
   type = "plugin_action"
   command = "alexeyco.git.open"
   ```

2. Happy path: focus an agent pane, open the TUI, make a commit, and quit; the
   summary arrives in the agent as one prompt prefixed `gitui session summary:`
   or `lazygit session summary:`.
3. Quit without making changes: nothing is sent.
4. Switch branch: the branch switch is reported.
5. Push with an upstream configured: the push is reported by the ahead-count
   decrease.
6. Close the TUI tab early: the session is cancelled and nothing is sent.
7. Invoke the action from a pane with no agent: the summary is kept on disk, the
   path is printed in the plugin log, and the pane waits for Enter before
   closing.
8. Inspect the log: `herdr plugin log list --plugin alexeyco.git`.

## Conventions

- Prefer existing ready-made plugins, integrations, and tools over building
  custom ones; only write new code when nothing suitable already exists.
- No `unwrap`/`expect` in production paths; errors are `Result<(), String>`.
- `#[allow(...)]` only with a comment explaining why.

## Releases

Before creating a release tag, run `make release-check TAG=v<version>` from the
target commit. The check verifies that the tag version matches both `Cargo.toml`
and `herdr-plugin.toml`; the release workflow runs the same check before CI or
artifact creation. The version lives in `Cargo.toml` and `herdr-plugin.toml` and
must match: bump both in the same commit. A release is cut by pushing a tag
`v<version>`. CI enforces the match on every pull request through its
`version-sync` job, and an `msrv` job reads `rust-version` from `Cargo.toml`,
installs that exact toolchain, and runs `cargo check --locked`. The release
workflow verifies the tag against both version files, runs the full CI suite
through `workflow_call`, and only then creates the release. It ships binaries
for `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`,
`x86_64-apple-darwin`, and `aarch64-apple-darwin`; the macOS binaries are
unsigned and not notarized.

# 10. Quality Requirements

The measurable side of the [quality goals](introduction-and-goals.md): each
scenario names its stimulus, the part it lands on, the response, and how the
response is verified.

- **Integrity**
  - **Read-only by construction** — when a session runs on any repository, the
    probes in `src/adapters/git.rs` issue only read-only git commands. Verified
    by review of that file and by the end-to-end suite on real temporary
    repositories.
- **Reliability**
  - **Held pane** — when pane mode fails or no agent is present, the pane prints
    one message and waits for Enter, or returns at once on a closed stdin.
    Verified by the hold cases in `tests/e2e.rs`, which run with a null stdin.
  - **Bounded prompt** — when the summary exceeds the cap, delivery cuts the
    prompt at 65 536 bytes on a UTF-8 boundary and appends a note naming the
    kept file. Verified by the session unit tests.
  - **Kept evidence** — when delivery fails or no agent exists, the session file
    stays on disk for at least 7 days. Verified by the session and state unit
    tests.
- **Compatibility**
  - **Stable argv** — when the action opens a pane, the non-popup pane-open argv
    keeps its fixed order and the plugin id `alexeyco.git`. Verified by the
    pane-open argument cases in `tests/e2e.rs`.
  - **Matching versions** — when a release is tagged, `Cargo.toml` and
    `herdr-plugin.toml` carry the same version. Verified by the version-match
    step in `.github/workflows/ci.yml` and by `make release-check`.
- **Performance**
  - **Fast verification** — when `make check` runs on the reference machine, the
    unit suite finishes in under 1 s and the end-to-end suite in under 30 s
    (measured 0.20 s and about 16 s on 2026-12-12). Verified by the
    `test result` lines of `make check`.
- **Maintainability**
  - **Lint-clean** — when the crate is built, clippy's `all` group produces no
    warning. Verified by `make lint`, which CI runs with `-D warnings`.
  - **Formatted documents** — when a change lands, every Markdown file passes
    Prettier and every spec file passes the spec format check. Verified by
    `make format-check` and `make spec-check`.

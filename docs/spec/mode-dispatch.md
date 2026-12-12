# Mode dispatch

## Purpose

Decides which role the binary runs in, the plugin's `open` action or the
entrypoint command of the plugin pane, from the entry-point environment
variables herdr sets. It also defines the error contract shared by both modes.

## Global Constraints

- Mode selection: `HERDR_PLUGIN_ENTRYPOINT_ID` set means pane mode; otherwise
  `HERDR_PLUGIN_ACTION_ID` set means action mode; otherwise the binary runs
  outside herdr.
- A marker counts as set only when its trimmed value is non-blank.
- Every failure prints one `herdr-gitui: {error}` message on stderr and exits
  with code 1.
- herdr CLI stderr in an error is trimmed and cut at 200 characters.
- Outside herdr the error is `invoked outside herdr plugin context`.
- Hold prompt: `herdr-gitui: press Enter to close`; one line is read from stdin,
  and a closed stdin returns immediately.

## Requirements

### Pane marker wins mode dispatch

The binary SHALL select its run mode from the entry-point environment, checking
the pane marker first: when `HERDR_PLUGIN_ENTRYPOINT_ID` is set it SHALL run
pane mode, otherwise when `HERDR_PLUGIN_ACTION_ID` is set it SHALL run action
mode, otherwise it SHALL treat the invocation as outside herdr.

#### Entrypoint marker only

- **WHEN** `HERDR_PLUGIN_ENTRYPOINT_ID` is set and `HERDR_PLUGIN_ACTION_ID` is
  unset
- **THEN** the process runs pane mode

#### Both markers set

- **WHEN** both `HERDR_PLUGIN_ENTRYPOINT_ID` and `HERDR_PLUGIN_ACTION_ID` are
  set
- **THEN** the process runs pane mode (the entrypoint marker wins, matching
  herdr's action-spawns-pane nesting)

#### Action marker only

- **WHEN** `HERDR_PLUGIN_ENTRYPOINT_ID` is unset or blank and
  `HERDR_PLUGIN_ACTION_ID` is set
- **THEN** the process runs action mode

### A marker counts as set only when non-blank

The dispatch SHALL treat an environment variable as unset when it is absent or
when its value consists only of whitespace; the check trims the value and
rejects the empty result.

#### Whitespace-only markers

- **WHEN** `HERDR_PLUGIN_ENTRYPOINT_ID` is `"   "` and `HERDR_PLUGIN_ACTION_ID`
  is `"\t"`
- **THEN** the process dispatches as Outside

### Every failure prints a single prefixed message and exits 1

When the entry point returns an error, the binary SHALL print
`herdr-gitui: {error}` to stderr and exit with code 1. The prefix applies to the
first line only: the error text can itself contain interior newlines — herdr CLI
stderr snippets are trimmed and cut at 200 characters but not newline-stripped —
so the contract is a single prefixed message, not a single physical line.

#### Action-mode failure

- **WHEN** action mode fails (for example an invalid plugin context)
- **THEN** stderr contains a single `herdr-gitui:`-prefixed message and the
  process exits 1 without any stdin prompt

### Outside invocation fails with a fixed error and no hold

When neither marker is set, the binary SHALL fail with the error message
`invoked outside herdr plugin context`, print it under the common prefix, exit
1, and SHALL NOT hold: `HERDR_PLUGIN_ENTRYPOINT_ID` is unset, so the pane hold
is skipped.

#### Running the binary from a plain shell

- **WHEN** the binary is executed with neither `HERDR_PLUGIN_ENTRYPOINT_ID` nor
  `HERDR_PLUGIN_ACTION_ID` set
- **THEN** stderr shows `herdr-gitui: invoked outside herdr plugin context`, the
  exit code is 1, and the process does not block on stdin

### Pane-mode failures hold the pane before exit

If an error occurs while `HERDR_PLUGIN_ENTRYPOINT_ID` is set — the variable is
re-checked at failure time, not only at dispatch — the binary SHALL hold the
pane before exiting with code 1, so an auto-closing plugin pane stays open until
the user has read the message.

#### Error inside a plugin pane

- **WHEN** pane mode fails with `HERDR_PLUGIN_ENTRYPOINT_ID` still set
- **THEN** the error is printed, the hold prompt appears, and the process exits
  1 only after the hold returns

### Hold waits for one Enter and never hangs on closed stdin

`hold_pane` SHALL print `herdr-gitui: press Enter to close` to stderr and read
exactly one line from stdin; a closed stdin (EOF) SHALL return immediately so
the hold never blocks a non-interactive run.

#### User presses Enter

- **WHEN** the hold prompt is displayed and the user presses Enter
- **THEN** `hold_pane` returns and the process proceeds to exit

#### Stdin already closed

- **WHEN** the hold prompt is displayed and stdin is at EOF
- **THEN** `hold_pane` returns without waiting

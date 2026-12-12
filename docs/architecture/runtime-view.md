# 6. Runtime View

Three scenarios cross at least three blocks: the action opening a session, the
pane running a session and delivering, and a pane-mode failure. Each diagram
carries its own numbering; the prose says only what the arrows cannot.

## The action opens a session

The main path when one TUI is installed and the placement is a tab.

```mermaid
sequenceDiagram
  autonumber
  participant herdr
  participant main
  participant action as action workflow
  participant settings as settings loader
  participant adapters
  herdr ->> main: spawn with HERDR_PLUGIN_ACTION_ID and the context JSON
  main ->> action: run with the herdr and state adapters
  action ->> adapters: read the context, resolve directory and caller
  action ->> adapters: config directory from HERDR_PLUGIN_CONFIG_DIR or plugin config-dir
  adapters ->> herdr: plugin config-dir alexeyco.git
  action ->> settings: load config.toml once
  action ->> adapters: find gitui and lazygit on PATH, read the saved choice
  alt no TUI installed
    action ->> herdr: plugin pane open, entrypoint setup, placement popup
  else one TUI installed
    action ->> herdr: plugin pane open, entrypoint open, cwd and env pairs, focus
    herdr -->> action: JSON reply with pane id and tab id
    action ->> herdr: tab focus, best effort
  else both installed
    action ->> herdr: plugin pane open, entrypoint picker, placement popup
  end
  action -->> herdr: exit 0
```

Step 2 hands the workflow its adapters, which is the only place they meet. Step
5 is skipped when `HERDR_PLUGIN_CONFIG_DIR` names the directory; when neither
source yields one, the defaults apply with a warning (ADR 0005). The pane-open
argv of step 9 is a fixed order — placement, optional direction, optional target
pane or workspace, `--cwd`, the `--env` pairs, `--focus` — because the pane
reads everything it needs from those pairs and never from the context JSON.

With both TUIs installed the picker popup takes over, and the handoff depends on
the placement:

- For every placement other than `popup`, the picker process saves the choice
  and opens the session pane itself; the action has already exited.
- For `popup`, the action creates a one-shot selection file, passes its path to
  the picker, and waits. The picker writes the chosen tool id into the file; the
  action then closes the picker popup and opens the chosen TUI as a second popup
  with the configured width and height. A cancelled picker writes nothing into
  the file and no TUI popup opens.

## The pane runs a session and delivers

The `open` entrypoint from first snapshot to delivery.

```mermaid
sequenceDiagram
  autonumber
  participant herdr
  participant pane as pane process
  participant git
  participant tui as TUI child
  herdr ->> pane: spawn, cwd is the repository
  pane ->> git: eight read-only probes, the before snapshot
  pane ->> tui: spawn without arguments in the repository, inherit the tty
  tui -->> pane: exit status 0
  pane ->> git: eight read-only probes, the after snapshot
  pane ->> pane: summary and outcome, written to a session file first
  alt outcome Deliver
    pane ->> herdr: agent prompt to the caller pane, capped at 65 536 bytes
    pane ->> pane: remove the session file
  else outcome NoChanges
    pane ->> pane: no file was written
  else outcome NoAgent, Killed, or Failed
    pane ->> pane: keep the session file, print the message, hold until Enter
  end
  pane ->> herdr: tab focus on the caller tab, best effort
  pane ->> herdr: plugin pane close, best effort
  pane -->> herdr: exit 0, or 1 for Killed and Failed
```

The session file is written before the delivery call so that a failed delivery
leaves the full summary on disk (step 7). Steps 11–12 run only for tab
placements: a popup session skips them because its process carries the plugin
context of the caller pane and a close would hit that pane; the popup closes by
itself when the process exits. If the user closes the tab while the TUI runs,
the pane process is killed before step 4; nothing is delivered, and any kept
file is pruned after 7 days.

## A pane-mode failure holds the message

The degradation path shared by every error in pane mode.

```mermaid
sequenceDiagram
  autonumber
  participant herdr
  participant main
  participant workflow as session, picker, or setup
  participant user
  herdr ->> main: spawn with HERDR_PLUGIN_ENTRYPOINT_ID
  main ->> workflow: run
  workflow --x main: error
  main ->> user: one line on stderr, prefixed herdr-gitui:
  main ->> user: press Enter to close, then read one line from stdin
  alt stdin is closed
    main ->> main: return at once
  end
  main -->> herdr: exit 1
  herdr ->> herdr: auto-close the pane
```

The hold exists because herdr closes a plugin pane as soon as its process exits;
without the read, the message would vanish before the user saw it. The same hold
runs on the no-agent path, where the session succeeded and the pane still waits
so the user can read where the summary was kept. Action-mode errors skip the
hold: nothing auto-closes there.

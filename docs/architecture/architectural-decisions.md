# 9. Architectural Decisions

Decisions the plugin must not silently re-litigate. Each record lives in
`docs/adr/`. No written record of the original discussions exists, so all five
were reconstructed on 2026-12-12 from the code, `herdr-plugin.toml`, and the
former `docs/how-it-works.md`; each record names the evidence used.

1. **[Run as one binary in two roles](../adr/0001-run-as-one-binary-in-two-roles.md)**
   — accepted, reconstructed 2026-12-12.
2. **[Infer the session from read-only snapshots](../adr/0002-infer-the-session-from-readonly-snapshots.md)**
   — accepted, reconstructed 2026-12-12.
3. **[Call herdr only through its CLI](../adr/0003-call-herdr-only-through-its-cli.md)**
   — accepted, reconstructed 2026-12-12.
4. **[Isolate workflows from adapters behind ports](../adr/0004-isolate-workflows-from-adapters-behind-ports.md)**
   — accepted, reconstructed 2026-12-12.
5. **[Degrade settings to defaults](../adr/0005-degrade-settings-to-defaults.md)**
   — accepted, reconstructed 2026-12-12.

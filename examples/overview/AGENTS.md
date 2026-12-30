# Working on jway Overview

Check `git status` and preserve local work. This optional application lives
in `examples/overview`. Run the commands below from this directory.

- Pick through the last presented scene. Resolve stable IDs after dispatch.
  Only committed layouts may configure clients.
- Keep titles, search text, keys, clipboard data, process IDs and client
  pixels out of traces. Send automated input only to private test displays.

Use `jihoop fetch --locked` for missing dependencies, then run
`jihoop test --offline splits/preview timeline/trace` without a display.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[layout and history](AGENTS-full.md#layout-and-history),
[local checks](AGENTS-full.md#local-checks)
or [integration checks](AGENTS-full.md#integration-checks).

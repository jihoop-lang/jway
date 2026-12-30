# Working on jway

Read the [README](README.md), check `git status` and preserve local edits.

- Keep the shared-memory server usable without a GPU, desktop session,
  C compiler, libwayland or wlroots. The caller owns compositor policy.
- Recheck window IDs after dispatch. A malformed client must leave other
  clients usable. Send automated input only to a private test display.
- Run modesetting tests only on a dedicated virtual card in an isolated guest.

For protocol work on Linux with local sockets available, run
`jihoop test --offline protocol/isolation protocol/pixels`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[server and clients](AGENTS-full.md#server-and-clients),
[output and examples](AGENTS-full.md#output-and-examples),
[focused checks](AGENTS-full.md#focused-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).

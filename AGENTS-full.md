# jway development guide

## Server and clients

Use the [public API](mod.jhp) and check the [supported protocols](docs/protocols.md)
for seat and output limits. Keep the server in Jihoop. Use `libjihoop.socket`
and `std.socket_stream` for transport. Bound message sizes, buffer extents,
descriptor queues and waits. Isolate malformed or stalled requests to the
responsible client.

- The server owns accepted sockets, queued descriptors and frame snapshots.
  Release each resource on retirement or disconnect. Resolve a saved window
  ID again after polling because a different client can reuse the slot.
  See [server lifetimes](docs/server.md).
- Keep focus, placement and input policy in the caller. Use the
  [headless driver](examples/driver.jhp) for controls and [automation.jhp](automation.jhp)
  for private test sessions. Keep the inherited control channel separate
  from client connections. Close sessions on every exit and reap clients.
- Send automated input only to the private display created for the test.
  Keep DRM/KMS and evdev opt-in and outside server policy. Run modeset tests
  only on a dedicated virtual card in an isolated guest. See [KMS](docs/kms.md).

## Output and examples

Keep EGL imports in the optional backend in [output/](output/) and Vulkan
composition in [output/vulkan.jhp](output/vulkan.jhp). The Vulkan example
imports Canvas. Complete draws that borrow DMA-BUF planes before dispatch.
With `gpu.Direct`, close the server before releasing the cache and canvas.

Prepare the relevant example from this repository root. Use
`jihoop -C examples/vulkan fetch --locked` for the [Vulkan example](docs/vulkan.md)
or `jihoop -C examples/overview fetch --locked` for [Overview](docs/overview.md).
Build the selected target with `jihoop build vulkan --offline` or
`jihoop build overview --offline`. Keep demo UI and workspace decisions
in the example. See its [local guide](examples/overview/AGENTS.md).

## Focused checks

Use `jihoop build --offline` for the headless command. Protocol fixtures
need local Unix sockets. They run without a desktop session.

| Change | Cases |
| --- | --- |
| Client isolation and shared memory | `protocol/isolation`, `protocol/pixels`, `protocol/bounds` |
| Clipboard and pointer grabs | `protocol/selection`, `protocol/drag` |
| Cleanup and embedding | `control/lifecycle`, `package/library`, `package/cache` |
| Vulkan scenes, nested input and gui | `vulkan/scene`, `vulkan/nested`, `vulkan/desktop` |
| Output and input logic without a display | `direct/release`, `kms/layout`, `vulkan/kms_cli`, `evdev/dropped` |
| Buffer import and export | `protocol/dmabuf` and, with a compatible GPU, `vulkan_dma/scanout` |

For shared behavior, choose `headless/shm` in gui or `wayland/composition`
in jterm with a private display. Check DMA-BUF presentation with
`headless/dma` in gui on compatible hardware.

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

A repeated scene traversal or damage calculation in a compositor can
belong in jway. Keep the hardware renderer in Canvas, reusable controls
in gui and window placement in the application.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

Treat `.jihoop/deps` as a cache. Edit the source checkout. From the consumer
use `jihoop path NAME` to check resolution and `jihoop fetch --local NAME DIR`
to fetch a locked commit. Use `jihoop update NAME --local DIR` to select a
new local commit when intended. Verify the revision before testing.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.

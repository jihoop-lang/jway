# Working across the Jihoop Project

This workspace contains independent Git repositories. Read the README and
local instructions in each repository you touch. Check its Git status and
preserve the user's work. Write `AGENTS.md` files in English. For a new
project, point its local guide to `../.github/AGENTS.md` and describe its
own design decisions and test commands.

## Improve the tools you use

Every project can improve its dependencies. Apply this principle to any
library, framework, tool or language, including ones added in the future.
One real application can reveal a shared bug or a missing capability.
Look for these opportunities even when the request only mentions the app.

1. While building a feature, notice where you copy helpers, depend on private
   details, pack typed values into integers or reconstruct arguments as text.
   Reduce the problem to a small example and state the expected behavior.
   Judge the cost by its effect on correctness and maintenance. Line count
   alone is a poor guide.
2. Check the public API, the revision the caller actually uses and how other
   callers solve the same problem. Follow the problem through dependencies
   until you find the component responsible for the behavior.
3. Use an existing API when it fits. If it was hard to discover, improve its
   documentation or examples. When a shared fix is in scope, correct the bug
   or add the smallest useful capability in the component that owns it. Use
   the improvement in the original caller. Keep product decisions in the app.
   Avoid adding public APIs for hypothetical needs.
4. Test the behavior in the owning component and the original user workflow.
   Cover boundary and failure cases, check affected consumers and remove
   obsolete workarounds. Keep default docs and examples in English and
   Korean translations in `*.ko.md` or `docs/ko/`. Test program behavior
   independently of how each edition presents its examples.
5. Before finishing, review any remaining workarounds. If an upstream fix
   is outside the task or the source is unavailable, report the reproducer,
   impact, relevant paths and a concrete proposed fix. Keep any necessary
   workaround small and explain when it can go.

## Examples of where to make a change

- If Backspace in Jem splits a visible character, check `tui/src/unicode.jhp`.
  Test the character boundary in tui and replay the edit in Jem. Cursor
  placement and undo decisions belong in the editor.
- If a future GUI app must implement Tab navigation in every dialog, check
  whether the framework can handle focus traversal. Add that capability
  there if missing. The app chooses the controls and their order.
- A manual that needs to repair generated links may expose a Folio bug.
  A repeated proof workaround may point to a missing lemma in libmath.
- For language semantics, check `jihoop/compiler`. Check `jihoop/lib/std`
  for shared operations, `jihoop/lib/libjihoop` for OS interfaces,
  `jihoop/compiler/pkg` for dependency resolution and `jihoop/compiler/tools`
  for installation.

## Write tests for people

Keep the project entry, dependencies and runtime resources in `project.jhp`.
Use `build.jhp` for build targets and `ci.jhp` for jobs that developers and
CI can run with the same arguments. Write scripts and helpers in Jihoop.
Use `std.task` for child processes with separate arguments.

Register default groups in `tests/main.jhp` and groups that need extra
tools in `tests/optional.jhp`. Import a file per topic with `pub import`.
Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `std.testing` and put shared helpers under
`testing/`. Do not add private test runners.

Use `jihoop test --groups` for an overview, `jihoop test --list` for IDs and
`jihoop test --show GROUP/CASE` to inspect the actual test. Run each new
case by ID. Include its group when the surrounding cases are relevant.
See `jihoop doc testing` and `jihoop doc tasks` for examples.

## Local verification and CI

- Run the smallest checks that exercise the change. Select cases with
  `jihoop -C REPO test GROUP/CASE` or choose a focused group. Check a relevant
  consumer when changing shared behavior. For documentation and CI changes,
  check the affected examples, links or workflow commands.
- For typing changes, cover accepted and rejected programs. For scripts,
  exercise the affected execution modes and argument handling. Keep Jihoop
  buildable from the bundled seed. Use an ordinary stage 1 build locally.
- Leave full repository and workspace suites, installation sweeps and
  unrelated optional checks to CI. Run them locally only on explicit
  request or when needed to reproduce a specific failure. Reuse valid
  caches. Do not clear them just to repeat a successful check.
- Jihoop release CI handles the stage 2/3 comparison, seed reproduction,
  packaging and archive checks on version tags. Do not repeat these locally
  before a push or release. Run a relevant step locally only when explicitly
  requested or debugging that step.
- Push commits or tags only when authorized. After pushing, report the
  commit or tag, local checks and an Actions link. Leave CI, deployments
  and releases running asynchronously. Do not watch, poll, sleep or block
  on completion unless the user explicitly asks. Distinguish checks that
  passed locally from remote results that are still unknown.

## Workspace setup

- If needed, run `./jihoop/bootstrap/stage1` from the workspace root and put
  `$PWD/jihoop/out` on PATH. See `.github/CONTRIBUTING.md` for full setup.
- Edit the source repository. Treat `.jihoop/deps` as a cache. From the
  consumer's manifest directory, `jihoop path NAME` shows the resolved path
  and `jihoop fetch --local NAME DIR` fetches a locked commit. To test a new
  local commit selected by the manifest, use `jihoop update NAME --local DIR`.
  Check that the consumer uses the intended revision.

## Working on jway

The shared instructions above come from the [workspace guide](../.github/AGENTS.md).
When refreshing them, keep this section with the project.

- Read the [README](README.md) for the supported Wayland protocols and
  the limits of the output and seat implementations.
- Keep the server in Jihoop. The shared-memory path must work without a
  C compiler, libwayland, wlroots, a GPU or a desktop session. Keep EGL
  imports in the optional backend under `output/`. Keep Vulkan composition
  in `output/vulkan.jhp` and import `canvas`
  in `examples/vulkan/`. The server itself has no graphics dependency.
  Fetch locked dependencies with `jihoop -C examples/vulkan fetch --locked` or
  `jihoop -C examples/overview fetch --locked` before testing either example.
- Use `libjihoop.socket` and `std.socket_stream` for transport. Bound message
  lengths, buffer extents, descriptor queues and waits. A bad request from
  one client must leave other clients usable.
- The server owns accepted sockets, queued descriptors and frame snapshots.
  Release each resource on retirement or disconnect. Resolve a saved window
  ID again after polling because another client can reuse the slot.
- Complete Vulkan draws with borrowed DMA-BUF planes before dispatch.
  When using `gpu.Direct`, close the server before releasing the cache and
  canvas. Keep DRM/KMS and evdev opt-in and separate from the server.
- Keep compositor policy in the caller. Use `examples/driver.jhp` for the
  headless controls and `automation.jhp` for the native automation interface. Send
  automated input only to the private display created for that test. Keep
  its inherited control channel separate from Wayland client connections.

### Focused checks

From the workspace root, run `jihoop -C jway build` and inspect
`jihoop -C jway test --list`. Select cases with `jihoop -C jway test GROUP/CASE`.

- Use `protocol/isolation` for malformed requests, `protocol/pixels` and
  `protocol/bounds` for shared buffers, `protocol/selection` for clipboard
  transfers and `protocol/drag` for pointer grabs.
- Use `control/lifecycle` for cleanup and `package/library` to check the
  public API from a separate Jihoop package.
- Use `package/cache` for texture lifetimes, `vulkan/scene` for a standalone
  canvas consumer and `vulkan/nested` for input and presentation. Use
  `vulkan/desktop` to check the same source against the full gui.
- Use `direct/release`, `kms/layout`, `vulkan/kms_cli` and `evdev/dropped`
  without a display. Use `vulkan_dma/scanout` for native import and export.
  Run modeset tests only on a dedicated virtual card in an isolated guest.
  See the [DRM/KMS guide](docs/kms.md) for setup and test IDs.
- Check an affected consumer with `jihoop -C gui test headless/shm` or
  `jihoop -C jterm test wayland/composition`. For DMA-BUF changes, use
  `protocol/dmabuf` and, on compatible hardware, `jihoop -C gui test headless/dma`.

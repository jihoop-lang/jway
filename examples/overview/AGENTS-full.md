# jway Overview development guide

## Layout and history

This application combines the local jway server with locked GUI packages.
Keep workspace policy, shortcuts and demo content here. Share scene
traversal and damage in jway and use `gui.widgets` for text input and
animation timing. Check the [manifest](project.jhp) and resolved package
paths before changing dependencies. Edit sources outside `.jihoop/deps`.

- In [layout.jhp](layout.jhp), keep previews separate from the committed
  split tree. Project pointer coordinates through the last presented
  scene. Resolve window IDs again after dispatch. Cancelled drops must
  leave clients at their original sizes. Keep other clients responsive
  while one is slow to acknowledge a resize.
- In [finder.jhp](finder.jhp), preserve selection by ID while searching
  across titles and app IDs. Keep focus in the search field until a choice.
- In [timeline.jhp](timeline.jhp), record presented geometry, relative
  times, numeric window IDs, actions and counters only. Never retain
  client buffers, pixels, titles, searches, keys, clipboard or process IDs.
- In [launch.jhp](launch.jhp), keep arguments separate, including empty
  values and values containing spaces. Keep automated input confined to
  the test's private display.

## Local checks

From this directory, fetch the lock with `jihoop fetch --locked` and
inspect `jihoop test --groups`. The [local groups](tests/main.jhp) run
without a display. Select cases with `jihoop test --offline GROUP/CASE`.

| Change | Cases |
| --- | --- |
| Drag and cancellation | `splits/preview`, `splits/order`, `splits/aspect` |
| Search and selection | `finder/unicode`, `finder/selection` |
| Trace contents and replay | `timeline/trace`, `timeline/replay` |
| Starting clients | `launch/arguments`, `launch/invalid` |

Register new topics via `pub import`. Use `std.testing`, give each test
a stable ID and observable outcome and run it by ID. Use `std.task` with
separate arguments for helpers. Check both the shared component and this
example when behavior spans packages.

## Integration checks

From the jway repository root, `jihoop build overview --offline` stages
the executable, fonts and license. Check the entry point with
`out/overview/bin/jway-overview --version`. Use `jihoop test --offline overview/launch`
for the launcher. With a private Vulkan session, select `overview/desktop`
for window movement, `overview/delayed` for slow clients or `overview/input`
for clipboard and IME routing. The Linux desktop uses libxkbcommon.

Keep guides and default docs in English. Check changed examples and links.
Leave broad checks to CI unless requested or needed to reproduce a failure.
Push only with authorization, report the revision, local checks and Actions
link, and leave CI running unless asked to monitor it.

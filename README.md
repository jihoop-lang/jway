# jway 1.1.0

[Manual](https://jihoop-lang.github.io/jway/) · [Korean](README.ko.md) · [Jihoop API](mod.jhp) · [Automation API](automation.jhp) · [Apache-2.0](LICENSE)

Write a Wayland compositor in Jihoop. Keep focus, placement and input
policy in your own event loop. Use the same server to run applications on
a private Linux display, with or without a GPU.

[Compose Jihoox applications](docs/jihoox.md) using two native child processes, then resize and focus their windows.

## Try the workspace overview

![Live windows in the three workspaces](site/overview.png)

On a Wayland desktop with Vulkan, Git and Jihoop 0.30.0 or later,
run these commands from the workspace root.

```sh
jihoop -C jway/examples/overview fetch --locked
jihoop -C jway build overview --offline
jway/out/overview/bin/jway-overview --demo
```

Drag a preview to another workspace or over the edge of a window.
**Esc** cancels the preview. Type a title, use the arrows and press
**Enter** to focus a match. **Super+Space** toggles the overview.
**Super+F** switches between tiled and floating windows. Inspect changed
regions with **Super+I** and step through frame history with **Super+R**.
The [overview guide](docs/overview.md) covers running your own programs.

## What changed in 1.0

- [Window policy](docs/policy.md) separates requests, keyboard focus,
  pointer targets and stacking. Keep serving other clients during a resize.
- [Scenes](docs/scene.md) place one surface tree in multiple views, pick
  through clips and track changes and frame callbacks per output.
- The [headless server](examples/headless.jhp) is a static x86-64 or
  AArch64 binary. It uses Jihoop sockets, shared memory and descriptor
  passing without a graphics dependency, libwayland or wlroots.
- The optional [Vulkan compositor](docs/vulkan.md) runs headless, inside a
  Wayland window or on a [DRM/KMS monitor](docs/kms.md). For projects
  upgrading from 0.4, add [canvas](https://github.com/jihoop-lang/canvas/tree/4633dd92366d762c12155fddafc2771f33a87beb)
  and replace `import jway.canvas as ui` with `import canvas as ui`.
  Instantiate `module output = scanout.Scanout(ui)` for KMS.

## Try the headless server

Use Git and [Jihoop 0.26.0 or later](https://jihoop-lang.github.io/jihoop/#install).
Install the headless compositor and check its version with

```sh
jihoop install jway
jihoop tool run jway -- --version
```

The first command is equivalent to
`jihoop install https://github.com/jihoop-lang/jway.git --branch main`.
To install your local checkout, run `jihoop install ./jway` from the
workspace root. Programs such as jterm only need this compositor for
display tests.

The [GUI example](examples/hello.jhp) needs a sibling `gui` checkout and
a Vulkan driver. Build Jihoop once with `./jihoop/bootstrap/stage1`.
The last three commands try the optional [Vulkan compositor](docs/vulkan.md).

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C gui fetch --locked
jihoop -C jway/examples/vulkan fetch --locked
jihoop -C jway build
jihoop -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/hello.bmp
jihoop -C jway build vulkan --offline
jway/out/jway-vulkan --device
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

The example waits for the first frame, changes the theme, resizes the
window, drags its title bar and writes the entire 960×640 output to a BMP.
`jihoop -C jway test example/hello` also compiles the example, runs the
binary with an empty `PATH` and compares both captures.

## Compose with Vulkan

`jway-vulkan --device` prints the selected device. Hardware drivers and
Mesa lavapipe both work. Set `options.vulkan = true` before
`way.open(ctx, width, height, options)` and inspect `way.renderer(d)`. This selects `JWAY_VULKAN` or
`$JWAY-vulkan`. The default `jway` still uses CPU composition.

On a Wayland desktop, try the [launcher](examples/nested.jhp) with
`jihoop run --offline jway/examples/nested.jhp -- "$PWD/gui/out/hello"`
after the build above. To connect several apps to the same socket, run
`jway/out/jway-vulkan --nested /absolute/private/socket 1280 800`.
The [Vulkan guide](docs/vulkan.md)
covers launching clients, adding a background or overlays and choosing
between the lightweight canvas and gui. See the [example](examples/vulkan/main.jhp)
and [nested event loop](examples/vulkan/nested.jhp).

## Drive a monitor

`jway/out/jway-vulkan --outputs /dev/dri/card1` lists cached connectors
without a modeset request. Use `--outputs-fd 7` to inspect a card or
lease held open by a launcher. `--device /dev/dri/card1` reports the preferred Vulkan
device for the card. On a dedicated card or DRM lease, use `--kms` or
`--kms-fd` and supply keyboard and mouse devices with `--input`.
Follow the [KMS guide](docs/kms.md) for permissions, setup and shutdown.

Add `--zero-copy` to sample linear XR24 or premultiplied AR24 DMA-BUFs
directly in Vulkan. On KMS the same option requires rendering straight
into two alternating scanout buffers. SHM windows can share the screen.
Use `options.zero_copy = true` for a private Vulkan session.
`way.info(w).direct` identifies a retained image and `.snapshot` tells you
whether the server also holds CPU pixels.

## Private sessions

Run `jihoop add jway` in your project to lock a commit from `main`
with the Jihoop automation module. To use a sibling checkout, run
`jihoop add jway path ../jway` instead. Put `jway` on `PATH` or set
`JWAY` to the executable's absolute path. Save this program as `main.jhp`
and run `jihoop run main.jhp -- /path/to/client`.

```jihoop
import "@jway/automation.jhp" as way
import std.arena { release }
import std.task { context }
import std.testing { expect, expect_equal }

fn main(argc: i64, argv: **u8) {
    let ctx = context(argc, argv)
    defer release(ctx.mem)
    let args = ctx.args
    expect(args.len == 1)
    let d = way.session(ctx, 1280, 960)
    let app = way.launch(d, [args[0]])
    let w = way.window(d, "", app)
    let frame = way.resize(w, 773, 491)
    expect(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    expect_equal(way.wait(app), 0)
    way.close(d)
}
```

`session` creates a private runtime directory. The compositor alone inherits
the control socket. `launch` uses the task's environment, sets `XDG_RUNTIME_DIR`
and `WAYLAND_DISPLAY` for the new display, and removes inherited desktop
and input method connections. The client keeps its `JIHOOP_GUI_BACKEND`.
Use `std.task.set_env` to set a temporary `HOME`. For a specific working
directory, environment or file descriptor, prepare `std.task.command`
and pass it to `way.start(d, &cmd)`.

Call `way.close(d)` when done, including before an early return. It reaps
remaining clients and removes the socket. Use `try_open`, `try_window` or
`try_clipboard_get` to inspect a failure as a `Result`. A test function
can pass its own `*Context` directly to `way.session`.

| Operation | What to expect |
| --- | --- |
| `window(d, title, app)`, `try_window(d, title, app, timeout)` | Wait for a mapped top-level by exact title and/or the connecting process ID. |
| `info(w)`, `after(w, frame)`, `inspect(w, after, width, height, timeout)` | Wait for a newer frame, optionally with matching logical dimensions. Inspect position, size, frame number, PID, focus, scale, fullscreen and DMA-BUF state. |
| `sync(w)`, `wait_pixels(w, predicate)` | A pong confirms dispatch. Use a pixel predicate for asynchronous drawing. Deadlines are in milliseconds. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | Raise, unfocus or configure a window. Use `inspect` to wait for fullscreen dimensions. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | Send a shortcut or individual Linux key events to the focused window. The US keymap uses the client's XKB data. |
| `type_text(w,"café")`, `text(w,"caf","é",2,2)` | ASCII uses keys. Other characters require text-input-v3. Preedit cursor positions are UTF-8 byte offsets or both −1. |
| `try_text(w,"","é",1,1)` | Inspect a `Result(str, str)` without closing the display. This cursor is invalid because byte offset 1 splits `é`. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,8)`, `scroll(w,-10,0)` | Coordinates are logical and relative to the window at gesture start. A client can request a move using the current press serial. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | Exchange UTF-8 selections with the focused client, up to 256 KiB. |
| `advance(d,ms)`, `frame_stats(d)` | Control presentation time and inspect rendered pixels, transfers and time in a [private session](docs/session.md). |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | Read tightly packed top-down BGRA buffer pixels, the composed output, or a 32-bit BMP. |

## Embed the server

Add the library with `jihoop add jway` and use `import jway as way` in
Jihoop. Start with a zeroed `way.Server` and
call `way.open(&server, path, width, height)`. Use an absolute, unused path
in a private directory. For an embedded connection, pass `null` and use
`way.attach(&server, fd)`. A successful attach transfers ownership of the
connected Unix socket. See [the external consumer](tests/consumer.jhp).

- Drive `way.poll(&server, timeout_ms, extra_fd)` in one thread. Use −1 for
  an infinite wait or for an unused descriptor. Its result is 2 for caller
  input, 1 for server activity, 0 for timeout and −1 for a server error.
- The server focuses each new top-level by default. Set `server.auto_focus`
  to `false` to choose focus yourself. `way.find` returns a mapped window.
  Keep its `id` and resolve it with `way.window` after polling. A client can
  close or reuse a slot while handling a request.
- `way.render` writes `width * height * 4` bytes in stacking order and clips
  to the output. This CPU path reads direct planes on demand. `way.close`
  releases snapshots, retained planes, descriptors and the listener.
- `way.scene` borrows visible snapshots and planes in stacking order. Use
  `server.revision` to detect changes, `way.hit` to locate a window and
  `way.watches` to integrate another event loop. See [server lifetimes](docs/server.md).
- A tiling compositor can call [`vk.images`](docs/vulkan.md#write-your-own-compositor)
  to borrow the current workspace's images in its own order. Set the clips,
  sizes and positions on the canvas before presenting the frame.
- `import jway.input.keys as keys` shares physical key names with automation.
  `keys.code("Return")` returns 28. `keys.physical("?", true)` and
  `keys.code("/")` both return 53. Unknown keys return zero.
- The [headless driver](examples/driver.jhp) is one policy and control loop.
  Run `out/jway /absolute/private/socket WIDTH HEIGHT` for a server without
  an input controller. `--control` requires an inherited local socket on
  standard input. Set `JWAY_TRACE=1` to trace incoming requests.

## Scope and checks

The [server](docs/protocols.md) supports xdg-shell v1 top-level windows
and popups, synchronized and desynchronized subsurfaces, input and opaque
regions, XR24 and AR24 shared memory, one keyboard and pointer seat,
UTF-8 selections and text-input-v3. It accepts up to 16 clients, 32 surfaces
and four virtual outputs, each up to 8192×8192. The example drivers use
one output. Cross-client drag and drop is unsupported.

For a single linear XR24 or AR24 DMA-BUF plane, build `jihoop -C jway build egl`
and request `options.dma = true`. This selects `JWAY_EGL` or
`$JWAY-egl` with `--dma` and needs surfaceless EGL, GLES 2 and a compatible
GPU. An embedded server can install an [importer](output/mod.jhp) before
clients connect. Keep its context alive until the server closes.
Use `options.dma = true` and `options.vulkan = true` to combine EGL import with Vulkan composition.

`jihoop -C jway ci --offline` checks the default groups at both optimization
levels. Choose optional hardware groups by ID. Use a dedicated virtual card
in an isolated guest for modeset tests.

The `receiver` checks use a socket pair. They exercise an initial configure
event that arrives in pieces while the compositor is drawing another frame.
The Overview test client waits up to four seconds for the requested event,
including any unrelated messages it reads along the way.

```sh
jihoop -C jway test --groups
jihoop -C jway test cli/version control/launch package/linux
jihoop -C jway test --show protocol/drag
jihoop -C jway test protocol/pixels protocol/isolation protocol/scale
jihoop -C jway test control/stream control/isolation package/library
jihoop -C jway test receiver/configure receiver/deadline
jihoop -C jway test control/clock control/difference scene/repaint outputs/hotplug
jihoop -C jway test vulkan/damage vulkan/clock vulkan/replay overview/desktop overview/delayed
jihoop -C jway test vulkan/scene vulkan/hello vulkan/nested
jihoop -C jway test kms/layout evdev/keyboard direct/release vulkan/kms_cli
jihoop -C jway test vulkan_dma/direct vulkan_dma/scanout vulkan_dma/repair
jihoop -C gui test headless/shm
jihoop -C jterm test headless/mouse wayland/composition wayland/resize
```

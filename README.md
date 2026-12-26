# jway 0.2.0

[Manual](https://jihoop-lang.github.io/jway/) · [한국어](README.ko.md) · [Jihoop API](mod.jhp) · [Script API](automation.jhps) · [Apache-2.0](LICENSE)

Build a small Wayland compositor in Jihoop or run a real Wayland client on a
private, headless Linux output. The default server is a static executable
for x86-64 and AArch64. It uses Unix sockets, shared memory and file
descriptor passing through Jihoop. It needs no C compiler, libwayland,
wlroots, GPU or desktop session.

The optional [Vulkan compositor](docs/vulkan.md) runs headless, inside
a Wayland window or on a [DRM/KMS monitor](docs/kms.md).
It uses the standalone `canvas` package for graphics.
You can use the same drawing code in a desktop built with the full gui.

## Try it

`jpm install jway --tag v0.2.0` installs the headless compositor from a matching GitHub
release or builds it with jbuild. Install it separately when you need a
Wayland server. Programs such as jterm only use it for display tests.
Run `jway --version` to check the installed compositor.

For Vulkan or DRM/KMS, download the separate `jway-vulkan` archive and its
`.sha256` file from [v0.2.0](https://github.com/jihoop-lang/jway/releases/tag/v0.2.0).
Follow the [Vulkan guide](docs/vulkan.md) to verify the archive and select a device.

Run these commands at the workspace root with the current sibling
`jihoop`, `jihoop-script` and `jbuild` checkouts built. The [GUI example](examples/hello.jhps)
also needs the sibling `gui` checkout and a working Vulkan driver.
jbuild pins Jihoop 0.18.1 in [toolchain](toolchain/jihoop.jihoop). If you
already have that compiler, set `JIHOOP` to its absolute path to skip the
toolchain fetch. The last three commands try the optional compositor.

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
(cd jway/toolchain && jihoop fetch --local jihoop ../../jihoop)
jbuild -C jway build
jbuild -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/hello.bmp
jbuild -C jway build vulkan
jway/out/jway-vulkan --device
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

The script waits for the first frame, changes the theme, resizes the
window, drags its title bar and writes the entire 960×640 output to a BMP.
`jbuild -C jway test example/hello` also compiles the script, runs the
binary with an empty `PATH` and compares both captures.

## Compose with Vulkan

`jway-vulkan --device` prints the selected device. Hardware drivers and
Mesa lavapipe both work. Use `way.session(body, vulkan=true)` and inspect
`way.renderer(d)` inside the callback. This selects `JWAY_VULKAN` or
`$JWAY-vulkan`. The default `jway` still uses CPU composition.

On a Wayland desktop, try the [launcher](examples/nested.jhps) with
`jihoop-script run --offline jway/examples/nested.jhps -- "$PWD/gui/out/hello"`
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
Use `way.session(body, zero_copy=true)` for a private Vulkan session.
`way.info(w).direct` identifies a retained image and `.snapshot` tells you
whether the server also holds CPU pixels.

## Script sessions

Add `dep jway path "../jway"` to the consuming package's `jihoop.jihoop`.
Set `JWAY` to the absolute path to `out/jway`, or put `jway` on `PATH`.
This example takes the path to a Wayland application as its first argument.

```text
import "@jway/automation.jhps" as way

way.session(fn(d) {
    let app = way.launch(d, [args[0]])
    let w = way.window(d, app=app)
    let frame = way.resize(w, 773, 491)
    assert(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    assert(way.wait(app) == 0)
})
```

Each `session` creates a private runtime directory and passes a separate
control socket to the compositor. Clients see only the Wayland socket.
`launch` takes an argument list and optional `vars` and `directory`.
It sets `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` for the private socket and
clears inherited desktop and input method connections. Since 0.1.1,
`launch` leaves `JIHOOP_GUI_BACKEND` unchanged. Clients can choose their
own backend. Set a temporary `HOME` in `vars` when testing apps that
write configuration. Return from the callback to close the display, reap
remaining direct children and remove the socket. Exceptions also run cleanup.

| Operation | What to expect |
| --- | --- |
| `window(d, title="", app=null, timeout=5000)` | Wait for a mapped top-level by exact title and/or the connecting process ID. |
| `info(w, after=0, width=0, height=0, timeout=4000)` | Wait for a newer frame, optionally with matching logical dimensions. Inspect position, size, frame number, PID, focus, scale, fullscreen and DMA-BUF state. |
| `sync(w)`, `wait_pixels(w, predicate)` | A pong confirms dispatch. Use a pixel predicate for asynchronous drawing. Deadlines are in milliseconds. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | Raise, unfocus or configure a window. Use `info` to wait for fullscreen dimensions. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | Send a shortcut or individual Linux key events to the focused window. The US keymap uses the client's XKB data. |
| `type_text(w,"hello 한글")`, `text(w,commit="한",preedit="글",first=3,last=3)` | ASCII uses keys. Other characters require text-input-v3. Preedit cursor positions are UTF-8 byte offsets or both −1. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,steps=8)`, `scroll(w,-10)` | Coordinates are logical and relative to the window at gesture start. A client can request a move using the current press serial. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | Exchange UTF-8 selections with the focused client, up to 256 KiB. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | Read tightly packed top-down BGRA buffer pixels, the composed output, or a 32-bit BMP. |

## Embed the server

Use `import jway as way` in Jihoop. Start with a zeroed `way.Server` and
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
- The [headless driver](examples/driver.jhp) is one policy and control loop.
  Run `out/jway /absolute/private/socket WIDTH HEIGHT` for a server without
  an input controller. `--control` requires an inherited local socket on
  standard input. Set `JWAY_TRACE=1` to trace incoming requests.

## Scope and checks

This single-output server supports xdg-shell top-level windows, ARGB8888
and XRGB8888 SHM, keyboard and pointer input, UTF-8 selections and
text-input-v3. It accepts up to 16 clients and 32 surfaces, with dimensions
up to 8192×8192. Popups, subsurfaces, drag-and-drop and multi-monitor
layouts are outside its scope.

For a single linear XR24 or AR24 DMA-BUF plane, build `jbuild -C jway build egl`
and request `way.session(body, dma=true)`. This selects `JWAY_EGL` or
`$JWAY-egl` with `--dma` and needs surfaceless EGL, GLES 2 and a compatible
GPU. An embedded server can install an [importer](output/mod.jhp) before
clients connect. Keep its context alive until the server closes.
Use `dma=true, vulkan=true` to combine EGL import with Vulkan composition.

```sh
jbuild -C jway test --groups
jbuild -C jway test cli/version control/launch package/linux
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C jway test vulkan/scene vulkan/hello vulkan/nested
jbuild -C jway test kms/layout evdev/keyboard direct/release vulkan/kms-cli
jbuild -C jway test vulkan_dma/direct vulkan_dma/scanout
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

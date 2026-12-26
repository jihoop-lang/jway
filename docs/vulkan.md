# Build a Vulkan Wayland compositor

jway handles client sockets, window state and committed pixels. The compositor
decides how to position windows and what to draw around them. The
[Vulkan adapter](../output/vulkan.jhp) turns each visible window into a
textured rectangle and lets Vulkan clip and blend the stack.

## Choose a device

Use the current jway and gui checkouts side by side. The optional compositor
build reads only [canvas](https://github.com/jihoop-lang/gui/tree/main/canvas)
from gui. It needs no fonts, widgets, image decoders or other packages.
The runtime needs Linux, glibc 2.34 or later, `libvulkan.so.1` and a Vulkan 1.1
driver. Build from the workspace root with Jihoop 0.18.1.

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
(cd jway/toolchain && jihoop fetch --local jihoop ../../jihoop)
jbuild -C jway build vulkan
export JWAY_VULKAN="$PWD/jway/out/jway-vulkan"
"$JWAY_VULKAN" --device
```

A Radeon device name, for example, means GPU rendering. Mesa lavapipe
usually reports `llvmpipe` and runs Vulkan on the CPU. To try it, select
your installation's driver manifest for that command. Here is one Linux
x86-64 example.

```sh
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json "$JWAY_VULKAN" --device
```

The driver choice also applies to apps that inherit the environment.
The static `jway` uses its own CPU compositor and needs no Vulkan driver.
If Vulkan startup fails, `jway-vulkan` reports an error.

## Run inside a Wayland desktop

The [launcher](../examples/nested.jhps) creates a private socket, opens a
1280 × 800 window on the parent display, then starts the client after the
first frame. Try one command at a time. The first needs the
[built gui example](start.md). The second needs Vulkan Tools with Wayland
support and a GPU with compatible DMA-BUF import.

```sh
jihoop-script run --offline jway/examples/nested.jhps -- "$PWD/gui/out/hello"
jihoop-script run --offline jway/examples/nested.jhps -- --dma vkcube --wsi wayland
```

Click to raise a window. Drag the gui client's title bar to move it.
The [event loop](../examples/vulkan/nested.jhp) forwards pointer, scroll
and physical key events received by the parent window. The server supplies
its US keymap to clients. Closing the outer window or exiting the launched
app ends the session. The launcher exposes no input commands to the desktop.

For multiple apps, keep the server open in one terminal. Copy the printed
absolute path to the second terminal and use it as `WAYLAND_DISPLAY` for
each client. Append `--dma` after the height to accept DMA-BUF.

```sh
dir=$(mktemp -d)
echo "$dir/display"
"$JWAY_VULKAN" --nested "$dir/display" 1280 800
rmdir "$dir"
```

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY=/absolute/path/to/display gui/out/hello
```

Both modes run a single output inside another compositor. Direct monitor
scanout through DRM/KMS and physical input devices are outside this example.

## Capture a headless frame

Set `vulkan=true` in [a Script session](session.md). The compositor renders
on demand when `way.output` or `way.screenshot` needs a new frame. The
session can run without a parent display.

```sh
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

Client transport is independent of composition. SHM works with hardware
and software Vulkan. Set `dma=true` as well to accept linear XR24 and AR24
[DMA-BUF](protocols.md) planes. EGL reads each imported plane into the
server's snapshot before the Vulkan upload. This path includes a CPU copy.

## Write your own compositor

For a project beside jway and gui, add the following dependencies to
`jihoop.jihoop`. The paths are relative to the manifest.

```text
dep jway path "../jway"
dep canvas path "../gui/canvas"
```

This complete example draws one offscreen frame. Replace the null socket
with a private absolute path and drive [the server loop](server.md) to accept
clients, or use [the running example](../examples/vulkan/main.jhp). Draw
a background before `vk.draw` and a panel or cursor after it.

```jihoop
import jway as way
import jway.output.vulkan as gpu
import canvas as ui
import std.io { println }

module vk = gpu.Vulkan(ui)

fn main() -> i64 {
    var s = zeroed(way.Server)
    var w = zeroed(ui.Window)
    var cache = zeroed(gpu.Cache(ui.Window, ui.Image))
    if !way.open(&s, null, 640, 480) { return 1 }
    if !ui.offscreen(&w, s.width, s.height) { way.close(&s); return 2 }
    let ok = ui.clear(&w, 0x18212e) && vk.draw(&s, &w, &cache) &&
             ui.fill(&w, ui.rect(0, 0, s.width, 4), 0x42b3a8) && ui.present(&w)
    if ok { println(ui.device(&w)) }
    vk.release(&w, &cache)
    ui.close(&w)
    way.close(&s)
    if ok { 0 } else { 3 }
}
```

Keep one zeroed cache per server and output window. A new frame uploads
the changed textures. Moving and restacking reuse them. A new draw retires
textures that left the scene. Release the cache before reusing either owner.
Closing the window frees all remaining images.

For a desktop with text, widgets and image loading, change just the
dependency to `dep canvas path "../gui"` and fetch gui's dependencies.
The import and render loop stay the same. To use another renderer, iterate
the borrowed [scene](server.md) or supply a module matching `gpu.Canvas`.

## Check the compositor

Run `jbuild -C jway test vulkan/scene vulkan/nested` to check a standalone
canvas build and two overlapping clients on a private display.
`vulkan/desktop` compiles the same consumer with the full gui and requires
its dependencies. These tests work with either a GPU or lavapipe.

The optional `vulkan_wsi/dma` and `vulkan_wsi/shm` cases launch
`vkcube --wsi wayland`. The first needs hardware DMA-BUF support. The
second uses lavapipe for the client. Set `JWAY_LAVAPIPE` to its driver
manifest if it is outside `/usr/share/vulkan/icd.d`. Use `vulkan_wsi/kwin`
with `kwin_wayland` and `dbus-run-session` to test a virtual parent display.

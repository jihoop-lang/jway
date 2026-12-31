# Build a Vulkan Wayland compositor

jway handles client sockets, window state and committed pixels. The compositor
decides how to position windows and what to draw around them. The
[Vulkan adapter](../output/vulkan.jhp) turns each visible window into a
textured rectangle and lets Vulkan clip and blend the stack.

## Run the prebuilt compositor

The runtime needs Linux, glibc 2.34 or later, `libvulkan.so.1` and a Vulkan 1.1
driver. Download the `jway-vulkan` archive for your CPU (`x86_64` or `aarch64`)
and its matching `.sha256` file from [v1.1.0](https://github.com/jihoop-lang/jway/releases/tag/v1.1.0).
Put just these two files in an empty directory and run the following commands there.

```sh
sha256sum -c jway-vulkan-*.tar.gz.sha256 && tar -xzf jway-vulkan-*.tar.gz
export JWAY_VULKAN="$PWD/bin/jway-vulkan"
"$JWAY_VULKAN" --version
"$JWAY_VULKAN" --device
```

## Build from source

Build from the workspace root with Jihoop 0.30.0 or later. The compositor uses
[canvas](https://github.com/jihoop-lang/canvas/tree/ae25242a2c19faa094c6b74af4f53a5b1bbb7e63) and needs no gui checkout.

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C jway/examples/vulkan fetch --locked
jihoop -C jway build vulkan --offline
export JWAY_VULKAN="$PWD/jway/out/jway-vulkan"
"$JWAY_VULKAN" --device
```

## Choose a device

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

The [launcher](../examples/nested.jhp) creates a private socket, opens a
1280 × 800 window on the parent display, then starts the client after the
first frame. Try one command at a time. The first needs the
[built gui example](start.md). The second needs Vulkan Tools with Wayland
support and a GPU with compatible DMA-BUF import.

```sh
jihoop run --offline jway/examples/nested.jhp -- "$PWD/gui/out/hello"
jihoop run --offline jway/examples/nested.jhp -- --zero-copy vkcube --wsi wayland
```

Click to raise a window. Drag the gui client's title bar to move it.
The [event loop](../examples/vulkan/nested.jhp) forwards pointer, scroll
and physical key events received by the parent window. The server supplies
its US keymap to clients. Closing the outer window or exiting the launched
app ends the session. The launcher exposes no input commands to the desktop.

For multiple apps, keep the server open in one terminal. Copy the printed
absolute path to the second terminal and use it as `WAYLAND_DISPLAY` for
each client. Append `--zero-copy` after the height for native DMA-BUF
import or `--dma` for EGL import.

```sh
dir=$(mktemp -d)
echo "$dir/display"
"$JWAY_VULKAN" --nested "$dir/display" 1280 800
rmdir "$dir"
```

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY=/absolute/path/to/display gui/out/hello
```

Both modes run inside another compositor. For a monitor, keyboard and
mouse on a separate seat, see [DRM/KMS output](kms.md).

## Capture a headless frame

Set `options.vulkan = true` in [a private session](session.md). The compositor renders
on demand when `way.output` or `way.screenshot` needs a new frame. The
session can run without a parent display.

```sh
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

Client transport is independent of composition. SHM works with hardware
and software Vulkan. Set `options.dma = true` as well to accept linear XR24 and AR24
[DMA-BUF](protocols.md) planes. EGL reads each imported plane into the
server's snapshot before the Vulkan upload. This path includes a CPU copy.

## Sample DMA-BUFs directly

Use `options.zero_copy = true` or `way.run_nested(ctx, argv, 1280, 800, options)`
to enable `--zero-copy`. The compositor imports one linear image per
`wl_buffer` and reuses it on later commits. It waits for implicit writer
fences and finishes rendering before releasing the buffer to the client.
Up to 128 imported buffers can be live across the display. Clients can
mix DMA-BUF and SHM windows.

This removes the CPU copy between a compatible client and Vulkan. A
headless capture reads the final composition, and a nested window may
still need SHM for its parent. Use [KMS](kms.md) with `--zero-copy`
to require direct rendering into the scanout buffers as well. The
compositor reports an error when required capabilities are missing.

Native import requires a driver that supports linear BGRA images with
[explicit DRM modifiers](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_image_drm_format_modifier.html),
DMA-BUF external memory and foreign queue ownership. The canvas checks
each descriptor with the kernel's
[DMA_BUF_IOCTL_EXPORT_SYNC_FILE](https://docs.kernel.org/driver-api/dma-buf.html)
before importing it.

## Write your own compositor

Add canvas as a direct dependency. Change the old `import jway.canvas as ui`
to `import canvas as ui`. The headless server remains independent of both
canvas and gui.

For a project beside jway, add the following dependencies to
`project.jhp`. The paths are relative to the manifest.

```text
pub fn dependencies() = [path("jway", "../jway"), path("canvas", "../canvas")]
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
    way.close(&s)
    vk.release(&w, &cache)
    ui.close(&w)
    if ok { 0 } else { 3 }
}
```

Keep one zeroed cache per server and output window. A new frame uploads
the changed textures. Moving and restacking reuse them. A new draw retires
textures that left the scene. Release the cache before reusing either owner.
Closing the window frees all remaining images.

For a tiling layout, call `vk.images(&s, &w, &cache, ids, images)` once
after `ui.clear`. Supply a slice of mapped window IDs and a writable
`[var]ui.Image` slice of the same length, up to `way.MAX_WINDOWS` entries.
Only include the workspace you intend to draw. An empty selection retires
all uploaded textures. The call returns false for an unmapped ID or an
upload failure. Use the results only on success.

Each image matches the ID at the same index, even if the window is
offscreen. Reorder or repeat an ID without uploading unchanged pixels.
Use `ui.round_clip`, `ui.blit` and `ui.unclip` to draw each tile. The cache
and the server own the images, including directly imported DMA-BUFs.
Finish presenting the frame before polling, preparing another frame or
closing either endpoint. See the [two-window example](../tests/vulkan.jhp).

For native import, add `module direct = gpu.Direct(ui)` beside `vk`.
Call `direct.install(&s, &w, &cache)` after opening both endpoints and
before polling. Check the result. Keep the cache at a stable address,
finish each draw before the next poll and close the server before
releasing the cache and window. See the [complete example](../examples/vulkan/main.jhp).

For a desktop with text, widgets and image loading, change just the
dependency to `path("canvas", "../gui")` and fetch gui's dependencies.
The import and render loop stay the same. To use another renderer, iterate
the borrowed [scene](server.md) or supply a module matching `gpu.Canvas`.

## Upload only changed pixels

Declare `module partial = gpu.Partial(ui)` and call `partial.enable(&cache)`
once on a stable, zeroed cache. Draw a complete [scene](scene.md) with
`vk.frame(&s, &w, &cache, &frame)`. Compute `scene.changes` against the
last successful presentation. Feed its old and new bounds to `ui.damage`
after clearing the window, along with any changed overlays. Expand edges
for filtering when the parent is scaled. A zero-sized rectangle marks an
explicitly unchanged frame. Omitting damage requests a full redraw.

Keep the last presented scene for input until the next presentation
succeeds. Read `ui.stats(&w)` after presenting. `vulkan/damage` moves two
4×3 patches through SHM and Vulkan and checks for 96-byte uploads.
`vulkan_dma/repair` moves a tile through two alternating DMA-BUF slots and
checks every output pixel through a third device.

## Check the compositor

Run `jihoop -C jway test vulkan/canvas vulkan/scene vulkan/nested` to check a standalone
canvas build and two overlapping clients on a private display.
`vulkan/desktop` compiles the same consumer with the full gui and requires
its dependencies. These tests work with either a GPU or lavapipe.

The optional `vulkan_wsi/dma` and `vulkan_wsi/shm` cases launch
`vkcube --wsi wayland`. The first needs hardware DMA-BUF support. The
second uses lavapipe for the client. Set `JWAY_LAVAPIPE` to its driver
manifest if it is outside `/usr/share/vulkan/icd.d`. Use `vulkan_wsi/kwin`
with `kwin_wayland` and `dbus-run-session` to test a virtual parent display.
Use `vulkan_wsi/direct`, `vulkan_wsi/direct_nested` and `vulkan_dma/direct`
to test direct buffers and `vulkan_dma/scanout` to inspect exported frames
without changing the display.

On a Mesa system with two GPUs that report different names,
`jihoop -C jway test vulkan_peer/client vulkan_peer/compositor` selects
the second GPU with `DRI_PRIME=1!` on one side at a time. The tests
compare the same buffer before and after composition at four window sizes.
The driver controls any internal transfers between GPUs.

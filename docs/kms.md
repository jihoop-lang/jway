# Drive a monitor with DRM/KMS

The [direct compositor](../examples/vulkan/display.jhp) uses Linux atomic
KMS to display one Vulkan output. It accepts Wayland clients on its own
socket. It needs a DRM card with modesetting rights or a live DRM lease.
There is no parent Wayland display.

![Two Wayland clients composited into the active VKMS framebuffer](@/kms-windows.png)

This frame came from a virtual Linux monitor. Both clients supplied DMA-BUF
images. Vulkan drew the windows and pointer into the buffer that the kernel
displayed. A separate observer read the result for this screenshot.

## Find the connector

Follow the [Vulkan build instructions](vulkan.md) at the workspace root.
Use a primary node such as `/dev/dri/card1`. These commands query the
cached connector and mode information and select a Vulkan device. Neither
requests a modeset.

```sh
jway/out/jway-vulkan --outputs /dev/dri/card1
jway/out/jway-vulkan --device /dev/dri/card1
```

For a line such as `474 HDMI-A-1 connected 2560x1440@60 active`, the connector
ID is `474`. IDs can change. An initial `unknown` status is possible before
the first mode probe. A render node such as `renderD128` cannot set modes.

If a launcher passes an open card or lease as descriptor 7, use
`jway/out/jway-vulkan --outputs-fd 7` to list the connectors it can access.
This borrows a duplicate. With `--outputs CARD` jway opens the card
read-only. On an otherwise unused card, Linux can activate its framebuffer
console when the last DRM file is closed, even after a read-only open.
Keeping the launcher's descriptor open avoids that transition.

`--device` with a DRM node uses `O_PATH` to read its device numbers without
opening a DRM file. KMS prefers the GPU connected to the output, even
when another GPU would normally rank higher. If a matching device is
unavailable, for example with VKMS, the usual Vulkan selection applies.
The atomic framebuffer tests still have to pass.

## Start a session

Use a dedicated seat with a free card or a lease for the target output.
Leave the primary card of a running desktop alone. The compositor does
not request a transfer of DRM master, negotiate a seat with logind or
switch virtual terminals. Use a private runtime directory and run as
the user authorized for the chosen devices.

The following command **changes the display**. Replace the card, connector
ID and keyboard and mouse paths with your own. Omit the `--input` arguments
for display-only use. The printed socket path is for the client terminal.

```sh
dir=$(mktemp -d)
echo "$dir/display"
jway/out/jway-vulkan --kms /dev/dri/card1 474 "$dir/display" \
  --input /dev/input/event3 --input /dev/input/event7 --zero-copy
rmdir "$dir"
```

Use connector ID `0` to select the first connected output with a usable
mode. An active output keeps its current mode. For an idle output jway
prefers the monitor's preferred mode. A launcher that supplies an open
DRM file or lease can replace `--kms /dev/dri/card1` with `--kms-fd 7` if
it passes that file as descriptor 7. Dedicate that file description to
jway. The lease must include the connector, CRTC and primary plane.

Start the [built gui example](start.md) from the workspace root in the
client terminal. Use the absolute path printed by the server.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY=/absolute/path/to/display gui/out/hello
```

Click to focus a window, drag its title bar and press Space to change the
theme. Escape closes the example client. To end the compositor, press
Ctrl+Alt+Backspace on an attached keyboard or send SIGINT or SIGTERM to
the compositor. Normal shutdown restores the previous KMS state before
freeing the framebuffers. A revoked lease, disconnected monitor or forced
kill can prevent restoration.

## Choose the buffer path

| Option | Wayland input | KMS output |
| --- | --- | --- |
| No flag | SHM | Try Vulkan DMA-BUF scanout, then mapped KMS buffers |
| `--dma` | SHM or EGL copy of a linear DMA-BUF | Same choice as above |
| `--zero-copy` | SHM or a directly sampled Vulkan DMA-BUF | Require two Vulkan DMA-BUF render targets that pass atomic tests |

For an end-to-end zero-copy path, the client must send a single linear
XR24 or premultiplied AR24 plane. SHM clients still work and require a
texture upload. The compositor blends into a linear XR24 primary plane.
It does not bypass composition for fullscreen windows. The startup log
names the Vulkan device and reports `Vulkan DMA-BUF scanout` or
`mapped KMS buffers`. If native import or scanout is unavailable,
`--zero-copy` stops before displaying a frame. To use the mapped fallback,
omit the flag. A mapped output copies the composed frame through the CPU.

Import `jway.output.scanout as scanout` and `canvas as ui`. Declare
`module output = scanout.Scanout(ui)`. Open the KMS display
and an offscreen canvas with matching pixel dimensions. Call
`output.prepare(&display, &window, false)` once. It tests both buffer slots
and returns `Direct`, `Mapped` or `Unavailable`. Pass true to require direct
scanout. After drawing, call `output.present(&display, &window, mode)`.
Close the KMS display before closing the canvas. To combine several input
devices, feed their key and button transitions into `ev.change(&held, code, down)`
on one zeroed `ev.Held`. It reports the first press and last release.

The [KMS API](../output/kms.jhp) takes a zeroed `kms.Display`. Use
`kms.probe` for discovery or `kms.open` to prepare an output. The `_fd`
variants duplicate a borrowed descriptor. For each slot, export a canvas
target with `ui.export_dmabuf`, call `kms.import_bgra`, close the exported
descriptor and call `kms.test`. Draw into the slot other than `display.front`
and finish with `ui.present_dmabuf` followed by `kms.present`. Blocking
commits make the previous slot reusable on return. Check `kms.connected`
during idle periods and check the return value of `kms.close`. The
[example loop](../examples/vulkan/display.jhp) includes error handling.

The example requires an independent CRTC and primary plane. It refuses
a cloned route or an active overlay or cursor on that CRTC. It exits on
output loss. It reads up to eight explicitly supplied [evdev devices](../input/evdev.jhp)
without grabbing them. It supports keys, relative pointer motion, three
buttons and wheel scrolling. Automatic seat discovery, touch, hotplug
reconfiguration and multi-monitor layout are outside this example.

## Verify in a guest

Run `jihoop -C jway test kms/lifecycle kms/layout kms/linux vulkan/kms_cli`
without a display. On a Vulkan driver with import and export support,
`jihoop -C jway test vulkan_dma/scanout` transfers ten frames through a
Wayland socket to a second Vulkan device and checks them on a third device.

The following optional tests **perform modesets**. Run them only in an
isolated guest on a dedicated virtual card. They check the driver before
proceeding. The two window tests pass a DRM descriptor through standard input. The
last test needs Vulkan DMA-BUF import and scanout support.

```sh
export JWAY_KMS_VIRTUAL=/dev/dri/card0
jihoop -C jway test kms_virtual/flips kms_virtual/lease kms_display/window
jihoop -C jway test kms_dmabuf/window
```

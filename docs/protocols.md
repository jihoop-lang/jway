# Protocols, buffers and limits

jway supports up to 16 clients, 32 surfaces, four [virtual outputs](scene.md)
and one pointer and keyboard seat. Buffer dimensions and physical output
modes are limited to 8192×8192. The [DRM/KMS example](kms.md) drives one
monitor and accepts explicit evdev inputs. The embedded server works without
a GPU or display session.

## Surface roles and input

- [Wayland core](https://wayland.app/protocols/wayland) includes
  `wl_compositor` v4, `wl_shm` v1 for ARGB8888 and XRGB8888, `wl_output` v3,
  `wl_subcompositor` v1 and `wl_seat` v5. Buffers use the normal transform
  with integer scales from 1 to 8. Input and opaque regions copy the requested
  rectangles before commit. A region must fit in 16 disjoint rectangles.
  Damage may exceed this limit and fall back to a larger repaint.
- A subsurface starts synchronized. Its buffer, scale, regions and frame
  callbacks wait for its parent. The parent commits sibling order and
  position even for a desynchronized child. A synchronized ancestor also
  synchronizes its descendants. Destroying a parent hides the branch.
- [xdg-shell v1](https://wayland.app/protocols/xdg-shell) supports toplevels
  and nested popups. Give a popup a mapped xdg parent and a complete
  positioner. jway applies anchor, gravity, offset and per-axis flip, slide
  and resize adjustments. Explicit grabs need a recent press serial from
  the same client. See [focus and dismissal](policy.md).
- The seat provides UTF-8 clipboard selection and text-input-v3. Touch,
  drag-and-drop, rotated buffers, parentless popups and later xdg-shell
  features such as repositioning are unsupported.

Use `jihoop -C jway test roles policy outputs` to exercise these sequences
on private sockets, including stale IDs and malformed requests.

## DMA-BUF support

Use `options.zero_copy = true` to sample linear XR24 and
premultiplied AR24 planes with [Vulkan](vulkan.md). The compositor
advertises linux-dmabuf v3 with modifier zero. The client chooses its
transport. SHM stays available. Only asynchronous buffer creation can
report a failed import to the client for a retry. An invalid immediate
creation disconnects that client.

For a single linear XR24 or AR24 DMA-BUF plane, build `jihoop -C jway build egl`
and request `options.dma = true`. This selects `JWAY_EGL` or
`$JWAY-egl` with `--dma` and needs surfaceless EGL, GLES 2 and a compatible
GPU. An embedded server can install an [importer](../output/mod.jhp) before
clients connect. Keep its context alive until the server closes.

`server.importer` handles opaque XR24. Set `server.argb_importer` separately
for premultiplied AR24. With EGL, create `egl.importer` and `egl.argb_importer`
from the same context. jway advertises only installed formats and releases
each plane with the importer that acquired it. Some [Vulkan clients](vulkan.md)
require both formats.

To retain a plane for direct rendering, provide `server.direct_importer`
for XR24 and `server.direct_argb_importer` for AR24. They take precedence
over copy importers of the same format. The server checks the implicit
writer fence on each commit with a one-second deadline. It sends
`wl_buffer.release` after the last surface switches buffers or unmaps.
Destroying a buffer object leaves pending and displayed planes alive.
The importer's `release` runs once after the last reference is gone, with
the descriptor still open. See [scene lifetimes](server.md).

## Check a client

```sh
jihoop -C jway test --groups
jihoop -C jway test --show protocol/drag
jihoop -C jway test protocol/pixels protocol/isolation protocol/scale
jihoop -C jway test control/stream control/isolation package/library
jihoop -C gui test headless/shm
jihoop -C jterm test headless/mouse wayland/composition wayland/resize
```

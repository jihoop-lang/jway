# Protocols, buffers and limits

This single-output server supports xdg-shell top-level windows, ARGB8888
and XRGB8888 SHM, keyboard and pointer input, UTF-8 selections and
text-input-v3. It accepts up to 16 clients and 32 surfaces, with dimensions
up to 8192×8192. The [DRM/KMS example](kms.md) drives a single monitor
and accepts explicit evdev inputs. Popups, subsurfaces, drag-and-drop
and multi-monitor layouts are outside its scope.

## DMA-BUF support

Use `way.session(body, zero_copy=true)` to sample linear XR24 and
premultiplied AR24 planes with [Vulkan](vulkan.md). The compositor
advertises linux-dmabuf v3 with modifier zero. The client chooses its
transport. SHM stays available. Only asynchronous buffer creation can
report a failed import to the client for a retry. An invalid immediate
creation disconnects that client.

For a single linear XR24 or AR24 DMA-BUF plane, build `jbuild -C jway build egl`
and request `way.session(body, dma=true)`. This selects `JWAY_EGL` or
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
jbuild -C jway test --groups
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

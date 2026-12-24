# Protocols, buffers and limits

This single-output server supports xdg-shell top-level windows, ARGB8888
and XRGB8888 SHM, keyboard and pointer input, UTF-8 selections and
text-input-v3. It accepts up to 16 clients and 32 surfaces, with dimensions
up to 8192×8192. Popups, subsurfaces, drag-and-drop, hardware input and
physical display output are outside its scope.

## DMA-BUF support

For a single linear XR24 DMA-BUF plane, build `jbuild -C jway build egl`
and request `way.session(body, dma=true)`. This selects `JWAY_EGL` or
`$JWAY-egl` with `--dma` and needs surfaceless EGL, GLES 2 and a compatible
GPU. An embedded server can install an [importer](../output/mod.jhp) before
clients connect. Keep its context alive until the server closes.

## Check a client

```sh
jbuild -C jway test --groups
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

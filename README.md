# jway

[한국어](README.ko.md)

A small Linux Wayland server library in Jihoop. The [headless compositor](examples/headless.jhp)
uses a private Unix socket and publishes no input control protocol to clients.
Build it from the workspace with `jbuild -C jway build`. Use the current
sibling Jihoop checkout for Unix listeners and buffered socket reads.

The default executable only needs Linux. To accept a single linear XR24
DMA-BUF plane as well, build `jbuild -C jway build egl` and select
`out/jway-egl` with `--dma`. This optional build uses surfaceless EGL and
GLES 2. An embedded server can supply its own [importer](output/mod.jhp)
before any client connects.

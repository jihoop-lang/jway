# jway

[한국어](README.ko.md)

A small Linux Wayland server library in Jihoop. The [headless compositor](examples/headless.jhp)
uses a private Unix socket and publishes no input control protocol to clients.
Build it from the workspace with `jbuild -C jway build`. Use the current
sibling Jihoop checkout for Unix listeners and buffered socket reads.

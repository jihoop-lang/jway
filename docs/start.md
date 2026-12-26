# Capture a private Wayland display

Use sibling Jihoop, Jihoop Script, jbuild, gui and jway checkouts. Build the toolchain first and fetch the locked gui dependencies. This sample client needs Vulkan. Run from their parent directory.

## Inspect the output

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
(cd jway/toolchain && jihoop fetch --local jihoop ../../jihoop)
jbuild -C jway build
jbuild -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/hello.bmp
```

The version command prints `jway 0.1.1`. Open `jway/out/hello.bmp`. The 960 × 640 image shows the output after changing theme, resizing and dragging the window. Keep automated input inside this private session.

![Full display after moving the example window](@/hello.png)

To render the compositor itself with Vulkan or show it inside another Wayland window, follow [Build a Vulkan Wayland compositor](vulkan.md).

[Troubleshooting](troubleshooting.md)

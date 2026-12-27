# Capture a private Wayland display

Use Git and a [Jihoop build from main](https://github.com/jihoop-lang/jihoop/tree/main).
The command `jihoop install jway` installs the headless compositor.
The catalog and project tasks were added after `v0.19.0`.

For the full example below, place the Jihoop, gui and jway checkouts side
by side and run `./jihoop/bootstrap/stage1` from the workspace root.
The sample client needs Vulkan.

## Inspect the output

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C gui fetch
jihoop -C jway build
jihoop -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/hello.bmp
```

The version command prints `jway 0.2.1`. Open `jway/out/hello.bmp`. The 960 × 640 image shows the output after changing theme, resizing and dragging the window. Keep automated input inside this private session.

![Full display after moving the example window](@/hello.png)

To render the compositor itself with Vulkan or show it inside another Wayland window, follow [Build a Vulkan Wayland compositor](vulkan.md).

[Troubleshooting](troubleshooting.md)

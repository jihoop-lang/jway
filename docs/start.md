# Capture a private Wayland display

Use Git and [Jihoop 0.26.0 or later](https://jihoop-lang.github.io/jihoop/#install).
The command `jihoop install jway` installs the headless compositor.

For the full example below, place the Jihoop, gui and jway checkouts side
by side and run `./jihoop/bootstrap/stage1` from the workspace root.
The GUI client needs Vulkan and Jihoop 0.30.0 or later for the checked pixel routines in Canvas.

## Inspect the output

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C gui fetch --locked
jihoop -C jway build
jihoop -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/hello.bmp
```

The version command prints `jway 1.1.0`. Open `jway/out/hello.bmp`. The 960 × 640 image shows the output after changing theme, resizing and dragging the window. Keep automated input inside this private session.

![Full display after moving the example window](@/hello.png)

To render the compositor itself with Vulkan or show it inside another Wayland window, follow [Build a Vulkan Wayland compositor](vulkan.md).

[Troubleshooting](troubleshooting.md)

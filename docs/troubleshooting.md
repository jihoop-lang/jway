# Troubleshooting

## The script cannot launch jway

Set `JWAY` to the absolute path of `jway/out/jway`. Set it from the workspace root before launching the script. Check that the file is executable.

## No first frame appears

Check `JIHOOP_GUI_ASSETS` and the Vulkan driver used by the client. Mesa lavapipe works for shared memory. Set `JWAY_TRACE=1` to inspect requests reaching the server.

[Capture a private Wayland display](start.md) · [Reference](https://github.com/jihoop-lang/jway/blob/main/README.md)

# Troubleshooting

## The program cannot launch jway

Set `JWAY` to the absolute path of `jway/out/jway`. Set it from the workspace root before launching the program. Check that the file is executable.

## No first frame appears

Check `JIHOOP_GUI_ASSETS` and the Vulkan driver used by the client. Mesa lavapipe works for shared memory. Set `JWAY_TRACE=1` to inspect requests reaching the server.

## Check the Vulkan output

Run `jway/out/jway-vulkan --device`. If you expected a GPU and see
`llvmpipe`, check render node access for that process, installed hardware
drivers and any filtering by `VK_DRIVER_FILES`. For hardware `vkcube`
try `--zero-copy` with native import or `--dma` with EGL. See the
[Vulkan guide](vulkan.md).

## Check a direct display

Use `--outputs` to check the card and connector ID. A DRM master error
means you need access to a free card or a live lease. Native import
and KMS scanout are separate capabilities. If `--zero-copy` fails, try
ordinary KMS output and check for `mapped KMS buffers` in the log.
See [DRM/KMS setup](kms.md).

[Capture a private Wayland display](start.md) · [Reference](https://github.com/jihoop-lang/jway/blob/main/README.md)

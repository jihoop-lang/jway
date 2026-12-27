# jway

Run Wayland apps on a private Linux display, send input and capture the result.

- [Capture a frame](start.md)
- [Examples](#examples)

## Guides

- [Private sessions](session.md) ![](@/jihoop/computer.svg) Start a client on an isolated socket and wait for its first frame.
- [Embed the server](server.md) ![](@/jihoop/chip.svg) Own the event loop, track live windows and compose an output in Jihoop.
- [Display protocols](protocols.md) ![](@/jihoop/board.svg) Compare shared memory with DMA-BUF and check client limits.

## Examples

Follow the gui example through a resize and a drag. All input stays on the private display.

### Capture the output

![A gui window on the private 960 × 640 display](@/hello.png)

The example saves the entire display, including the margins. [Get started →](start.md)

### Resize a window

```jihoop
let app = way.launch(d, [ctx.args[0]])
let w = way.window(d, "", app)
let frame = way.resize(w, 773, 491)
expect(frame.width == 773 && frame.height == 491)
```

Pass the application path as the first argument to the session program. [Private sessions →](session.md)

### Drag the title bar

```jihoop
way.drag(w, 30, 24, 126, 96, 8)
let moved = way.info(w)
expect(moved.x == 96 && moved.y == 72)
way.screenshot(d, ctx.args[1])
```

The example window starts at the origin. Inspect its position after the drag. [Private sessions →](session.md)

## Resources

- [Vulkan compositor](vulkan.md) Draw windows with canvas and run inside another Wayland display.
- [DRM/KMS output](kms.md) Drive one monitor and compose DMA-BUF images directly with Vulkan.
- [Troubleshooting](troubleshooting.md) Locate the server and diagnose a missing first frame.
- [gui](https://jihoop-lang.github.io/gui/) Build the Wayland client in this example.
- [GitHub ↗](https://github.com/jihoop-lang/jway) Browse the jway source, examples and test plan.

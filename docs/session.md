# Control a private display from Script

Add `dep jway path "../jway"` to the consuming package's `jihoop.jihoop`.
Set `JWAY` to the absolute path to `out/jway`, or put `jway` on `PATH`.
This example takes the path to a Wayland application as its first argument.

```text
import "@jway/automation.jhps" as way

way.session(fn(d) {
    let app = way.launch(d, [args[0]])
    let w = way.window(d, app=app)
    let frame = way.resize(w, 773, 491)
    assert(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    assert(way.wait(app) == 0)
})
```

## Choose an output

`way.renderer(d)` returns `"cpu"` for the default session. With
`way.session(body, vulkan=true)` it reports the Vulkan device selected by
`JWAY_VULKAN` or `$JWAY-vulkan`. An explicit `executable` takes priority.
`dma=true` enables EGL import with a CPU copy. Set `zero_copy=true` to
select Vulkan with direct DMA-BUF import. Choose at most one of these
two flags, including in `run_nested`.

Check `way.info(w).dma` for the actual transport and `.direct` for a
retained Vulkan image. On a direct frame `.snapshot` stays false through
`way.output(d)`. Requesting `way.pixels(w)` reads and caches that window's
pixels until its next buffer commit. A screenshot always reads the
composed output.

`way.run_nested([program, ...args], width=1280, height=800, dma=false)` opens
a [Vulkan compositor](vulkan.md) in a parent Wayland window. It returns
the client exit code, or zero when the parent closes first. The optional
`vars` and `directory` apply only to the client.

## Session cleanup

Each `session` creates a private runtime directory and passes a separate
control socket to the compositor. Clients see only the Wayland socket.
`launch` takes an argument list and optional `vars` and `directory`.
It sets `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` for the private socket and
clears inherited desktop and input method connections. Since 0.1.1,
`launch` leaves `JIHOOP_GUI_BACKEND` unchanged. An explicit value in
`vars` reaches the client. If the variable is missing, it stays unset.
Set a temporary `HOME` in `vars` when testing apps that
write configuration. Return from the callback to close the display, reap
remaining direct children and remove the socket. Exceptions also run cleanup.

## Window and input API

| Operation | What to expect |
| --- | --- |
| `window(d, title="", app=null, timeout=5000)` | Wait for a mapped top-level by exact title and/or the connecting process ID. |
| `info(w, after=0, width=0, height=0, timeout=4000)` | Wait for a newer frame, optionally with matching logical dimensions. Inspect position, size, frame number, PID, focus, scale, fullscreen and DMA-BUF state. |
| `sync(w)`, `wait_pixels(w, predicate)` | A pong confirms dispatch. Use a pixel predicate for asynchronous drawing. Deadlines are in milliseconds. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | Raise, unfocus or configure a window. Use `info` to wait for fullscreen dimensions. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | Send a shortcut or individual Linux key events to the focused window. The US keymap uses the client's XKB data. |
| `type_text(w,"hello 한글")`, `text(w,commit="한",preedit="글",first=3,last=3)` | ASCII uses keys. Other characters require text-input-v3. Preedit cursor positions are UTF-8 byte offsets or both −1. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,steps=8)`, `scroll(w,-10)` | Coordinates are logical and relative to the window at gesture start. A client can request a move using the current press serial. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | Exchange UTF-8 selections with the focused client, up to 256 KiB. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | Read tightly packed top-down BGRA buffer pixels, the composed output, or a 32-bit BMP. |

## Wait for a redraw

A key event can arrive before the client paints. Save the current frame number and wait for a later one, as in [the gui example](../examples/hello.jhps). If the content matters, use `wait_pixels` to check the change itself.

```jhps
let first = way.info(w)
way.key(w, "Space")
way.info(w, after=first.frame)
```

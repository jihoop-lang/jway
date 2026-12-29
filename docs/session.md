# Control a private display with Jihoop

Run `jihoop add jway` in your project to lock a commit from `main`
with the Jihoop automation module. To use a sibling checkout, run
`jihoop add jway path ../jway` instead. Put `jway` on `PATH` or set
`JWAY` to the executable's absolute path. Save this program as `main.jhp`
and run `jihoop run main.jhp -- /path/to/client`.

```jihoop
import "@jway/automation.jhp" as way
import std.arena { release }
import std.task { context }
import std.testing { expect, expect_equal }

fn main(argc: i64, argv: **u8) {
    let ctx = context(argc, argv)
    defer release(ctx.mem)
    let args = ctx.args
    expect(args.len == 1)
    let d = way.session(ctx, 1280, 960)
    let app = way.launch(d, [args[0]])
    let w = way.window(d, "", app)
    let frame = way.resize(w, 773, 491)
    expect(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    expect_equal(way.wait(app), 0)
    way.close(d)
}
```

`session` creates a private runtime directory. The compositor alone inherits
the control socket. `launch` uses the task's environment, sets `XDG_RUNTIME_DIR`
and `WAYLAND_DISPLAY` for the new display, and removes inherited desktop
and input method connections. The client keeps its `JIHOOP_GUI_BACKEND`.
Use `std.task.set_env` to set a temporary `HOME`. For a specific working
directory, environment or file descriptor, prepare `std.task.command`
and pass it to `way.start(d, &cmd)`.

Call `way.close(d)` when done, including before an early return. It reaps
remaining clients and removes the socket. Use `try_open`, `try_window` or
`try_clipboard_get` to inspect a failure as a `Result`. A test function
can pass its own `*Context` directly to `way.session`.

## Choose an output

`way.renderer(d)` reports `"cpu"` for the default output. To choose a backend,
start with `var options = zeroed(way.Options)` and set `options.vulkan = true`
before `way.open(ctx, width, height, options)`. The compositor runs
`JWAY_VULKAN` or `$JWAY-vulkan`. You can also specify `options.executable`.
Set `options.dma` for EGL import or `options.zero_copy` for direct Vulkan
import. These two flags are mutually exclusive.

`way.info(w).dma` identifies a DMA-BUF frame. With direct import,
`.direct` stays true and `.snapshot` stays false through `way.output(d)`.
Calling `way.pixels(w)` caches a CPU snapshot until the next commit.

`way.run_nested(ctx, argv, 1280, 800, options)` opens a [Vulkan compositor](vulkan.md)
inside a parent window. It returns the client exit status or zero when the
parent closes first. Only the parent delivers input in this mode.

## Window and input API

If a new window takes keyboard focus during a drag, send motion, scrolling
and button releases to the original window. Call `way.focus` afterward to
switch both targets.

| Operation | What to expect |
| --- | --- |
| `window(d, title, app)`, `try_window(d, title, app, timeout)` | Wait for a mapped top-level by exact title and/or the connecting process ID. |
| `window_by_app_id(d, id, app)`, `try_window_by_app_id(d, id, app, timeout)` | Match a nonempty application ID exactly, even if the title changes with the open document. Pass the launched app to restrict the match to its PID, or `null` for any process on this display. |
| `app_id(w)`, `title(w)` | Read the current client-supplied ID and title without waiting for a new frame. Either value can be empty. |
| `info(w)`, `after(w, frame)`, `inspect(w, after, width, height, timeout)` | Wait for a newer frame, optionally with matching logical dimensions. Inspect position, size, frame number, PID, focus, scale, fullscreen and DMA-BUF state. |
| `sync(w)`, `wait_pixels(w, predicate)` | A pong confirms dispatch. Use a pixel predicate for asynchronous drawing. Deadlines are in milliseconds. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | Raise, unfocus or configure a window. Use `inspect` to wait for fullscreen dimensions. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | Send a shortcut or individual Linux key events to the focused window. Names include `F1` to `F12`. The US keymap uses the client's XKB data. |
| `type_text(w,"café")`, `text(w,"caf","é",2,2)` | ASCII uses keys. Other characters require text-input-v3. Preedit cursor positions are UTF-8 byte offsets or both −1. |
| `try_text(w,"","é",1,1)` | Inspect a `Result(str, str)` without closing the display. This cursor is invalid because byte offset 1 splits `é`. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,8)`, `scroll(w,-10,0)` | Coordinates are logical and relative to the window at gesture start. A client can request a move using the current press serial. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | Exchange UTF-8 selections with the focused client, up to 256 KiB. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | Read tightly packed top-down BGRA buffer pixels, the composed output, or a 32-bit BMP. |

To hold Shift across a window switch, call `way.key_down(a, "Shift")`,
`way.focus(b)`, `way.key(b, "a")` and `way.key_up(b, "Shift")`. The second
window receives an uppercase A with the US keymap. Calling `way.blur(a)`
before changing focus clears the held keys.

## Wait for a redraw

A dispatched key may still be waiting for a redraw. Save the current
frame number before pressing Space and wait for a newer one, as in the
[gui example](../examples/hello.jhp). Use `wait_pixels` when the visual
result matters.

```text
let first = way.info(w)
way.key(w, "Space")
way.after(w, first.frame)
```

## Measure a frame

`way.info(w).damage_pixels` counts changed buffer pixels in the latest
frame. `.copied` counts bytes the server copied into the snapshot and
`.commits` includes commits without a new buffer. Older servers report
−1 for unavailable counters. `way.frame_stats(d)` composes the current
output once. Repeated reads and `way.output(d)` reuse that revision.
Compare `damage_pixels` with `render_pixels`, then inspect `upload_bytes`,
`copy_bytes` and `frame_ns`. The output counters exclude the socket reply
and per-window snapshot copies. Elapsed nanoseconds depend on the driver.

For deterministic frame callbacks, call `way.advance(d, 0)` before
launching clients. Wait for a commit, then call `way.advance(d, 16)`
to present the visible layers at 16 ms. Times are absolute, nondecreasing
milliseconds up to 2147483647. `try_advance` returns an error for a
backward step. Inspecting pixels or statistics alone never makes a
callback due in this mode. Process deadlines and client clocks still use
real time. See `control/clock`, `vulkan/clock` and `vulkan/damage`.

## Compare a replay with a full render

Call `way.compare(d)` after each step. The driver freezes dispatch while
comparing the current output with a fresh full CPU render. It reads direct
planes on demand and leaves frame counters and the presentation clock
alone. `way.try_compare(d)` returns the first difference as an error with
the revision, virtual time, coordinates, BGRA channel and both values.
The comparison is exact. Use opaque clients at scale 1 to isolate damage
bugs from differences in texture filtering or alpha rounding.

The [replay test](../tests/compositor.jhp) moves one real client across
another and outside the output at 16 fixed instants. It waits for the
client's response before moving on. Run `jihoop test vulkan/replay` with
the [Vulkan example](vulkan.md) dependencies available. The test compares
the two renderers at every instant as well as checking each against the
full render.

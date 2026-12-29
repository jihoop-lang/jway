# Present and pick a frame

A compositor can show a client at full size and again in a preview. Give
each placement a positive **view ID** and use the same **surface ID** for
both. The view ID identifies the occurrence the user saw. The surface ID
identifies the source texture and the recipient of input.

```jihoop
import jway as way
import jway.scene as scene

fn previews(s: *way.Server, f: *scene.Frame, id: i64) -> bool {
    let screen = scene.rect(0, 0, 900, 600)
    scene.begin(f, s, 900, 600) &&
    scene.place(f, 1, id, scene.rect(0, 0, 640, 480), screen) &&
    scene.place(f, 2, id, scene.rect(680, 32, 240, 180), screen)
}
```

Pass the full destination to `scene.place` even when part of it is outside
the output. In this example the last 20 pixels of view 2 are clipped.
The parent transformation and the outer clip also apply to popups and
subsurfaces. A popup may extend beyond its parent's bounds. The limit
is 64 layers per frame including repeated descendants. View IDs must be
unique within a frame. Reuse them across frames for accurate damage.

Use `scene.layers(&frame)` to iterate over the placed layers in paint order.
After placing another view, take a fresh slice. Likewise,
`way.rectangles(&damage)` returns the rectangles in a damage region.

Use `scene.rounded(&frame, view, radius)` to round the root in logical
pixels. Pick tests and CPU rendering use pixel centers. A child can still
extend beyond the rounded parent. For custom drawing use `layer.src` in
buffer pixels, `layer.dst` in output coordinates and `layer.clip` for the
outer clip. These rectangles keep a heavily magnified child drawable even
when its full `layer.bounds` exceeds the canvas coordinate range.

Keep a copy of the last successfully presented `scene.Frame`. It contains IDs,
geometry and input regions. It borrows no pixel or plane handles.

- `scene.pick(&frame, x, y)` searches front to back through the visible
  clips and input regions. A miss has `id == 0`. The result contains
  `view`, `root`, the actual surface `id` and surface-local `x`, `y`.
- During a drag, pass the saved `view` and `id` to
  `scene.locate(&frame, view, id, x, y)`. This keeps the inverse transform
  outside the clip. A removed occurrence yields a miss.
- After each poll, resolve the hit again with `way.window`. Check
  `way.mapped` and that `way.toplevel(w).id` still matches `root`.
  The [floating example](../examples/vulkan/seat.jhp) demonstrates this
  check. See [window policy](policy.md) for forwarding input.
- `scene.current(&server, &frame)` checks the session, output mode and
  source commits before rendering. Input can still use an older presented
  layout while a new layout is pending.

## Virtual outputs

`way.open` creates output 1 at (0, 0), scale 1 and 60,000 mHz. Add a second
with `way.add_output(&server, way.rect(900, 0, 640, 480), 2, 75000)`.
The returned ID is positive on success. This advertises a 1280×960 mode at
75 Hz. Bounds and scene coordinates stay in logical pixels.

Use `way.outputs` to enumerate active IDs and `way.output` to inspect one
before the next change. `way.change_output` updates bounds, scale and
refresh. `way.remove_output` removes a secondary output, moves its fullscreen
and maximized assignments to output 1 and retires its ID. The primary
origin stays fixed. Clients receive mode updates and surface enter/leave
events for each binding according to desktop geometry.

`scene.desktop(&frame, &server, id)` projects the whole desktop onto one
output. A window straddling two outputs has different local coordinates,
visible areas and damage in each. Keep separate frame histories and clocks.
For a custom layout bound to an advertised output, use
`scene.begin_output(&frame, &server, id)` and then `scene.place` in paint
order. Use `scene.begin` for an independent target with its own dimensions.

## Repaint a retained CPU buffer

```jihoop
import jway as way
import jway.scene as scene

fn update(s: *way.Server, prior: *scene.Frame, data: *u8, bytes: i64) -> bool {
    var next = zeroed(scene.Frame)
    var damage = zeroed(scene.Region)
    if !scene.desktop(&next, s, 1) ||
       !scene.changes(s, prior, &next, &damage) ||
       !scene.paint(s, &next, &damage, data, bytes) {
        *prior = zeroed(scene.Frame)
        return false
    }
    *prior = next
    true
}
```

Keep one zeroed `prior` per destination buffer, including each buffer in
a rotating pair. The first paint, a mode change or lost history needs a
full refresh. If a target is replaced or submission fails, clear its prior
frame. Use `scene.render` for a complete reference image. Both CPU paths
write opaque, tightly packed BGRA on black at the frame's logical size.

`scene.changes` handles moves, scaling, changes in clip and stacking, and
damage on each visible source. Opaque upper layers can hide lower damage.
Call `scene.translucent(&frame, view)` before computing damage when a custom
mask leaves holes in a view. Add damage from decorations and backgrounds
with `scene.add_damage`. `scene.damage_pixels` counts the union.

At commit, jway combines [surface and buffer damage](https://wayland.app/protocols/wayland#wl_surface:request:damage_buffer)
using the committed buffer scale. `w.damage` is in source pixels.
`w.copied` counts bytes copied for the last source update. With no hints
or a changed size, scale or format, jway refreshes the entire source.
`way.damage_since(w, old_frame, &region)` combines up to eight updates
and falls back to the full source for older textures.

For [Vulkan](vulkan.md), instantiate `gpu.Partial(ui)` and enable it once
on a cache that supports rectangular uploads. Enable `gpu.Shaped(ui)` too
for rounded roots or cropped source images. The adapter's `frame`
draws the visible layers with the same clips used for picking. A repeated
source uploads once. `cache.upload_bytes` reports the bytes sent in this
batch. Finish draws with borrowed planes before dispatching again.

## Present at a controlled time

Set `server.schedule_frames = true` to defer client callbacks until present.
Otherwise callbacks run on commit as in the headless driver.

1. Keep a zeroed `scene.Clock` per output. When a repaint is pending,
   `scene.wait(&clock, &server, id, now)` gives the remaining milliseconds,
   zero when ready or −1 for an invalid output or clock.
2. Supply monotonic milliseconds or advance virtual time by the returned
   delay. A late frame skips missed intervals. At 60 Hz the deadlines
   from zero are 17, 34, 50 and 67 ms.
3. After successful presentation, call `scene.finish(&server, &frame, now)`
   and `scene.tick(&clock, &server, id, now)`. Only visible callbacks up
   to the captured commit complete, once across all views and outputs.
   A removed output or a previous session cannot complete a stale frame.

If a client exits during presentation, `scene.finish` continues sending
callbacks to the other clients. A valid `way.frame_done` still succeeds
when the client's connection fails. Finish using borrowed images before
the next `way.poll`, which releases the disconnected client's resources.
You can test this with `jihoop -C jway test scene/disconnect`.

Run `jihoop -C jway test scene outputs damage seat` for rotating buffers,
replayed input, hotplug and deterministic callback timing.

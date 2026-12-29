# Choose a window policy

Start with the [embedded server](server.md). For manual focus set
`server.auto_focus = false`. For manual handling of shell requests set
`server.manage_requests = true` before polling. The default server handles
moves and fullscreen requests immediately, keeps the current size on
maximize and reports requests through the same queue.

## Read changes after dispatch

Drain `way.next_event(&server)` after every poll, including polls that
did not change any pixels. Events carry stable IDs. Resolve a fresh window
with `way.window(&server, id)` and check its role before acting. A surface
can be created and destroyed during one dispatch.

| Event | Payload and meaning |
| --- | --- |
| `Created`, `Destroyed` | Surface ID. A new surface may still have no role. |
| `Mapped`, `Unmapped` | Surface ID. Both transitions can recur during one lifetime. |
| `Metadata` | Surface ID. Inspect `title`, `app_id`, `transient_for` and size limits before the next dispatch. |
| `Configured` | ID, configure serial, requested width and height |
| `Acknowledged` | ID and the serial accepted by the client |
| `Committed` | ID, source frame number and configure serial applied at commit |
| `MoveRequested`, `ResizeRequested` | ID and button serial. Resize adds the xdg edge value. |
| `FullscreenRequested`, `MaximizeRequested` | ID and desired state. `requested_output` holds the latest fullscreen preference, or 0. |
| `MinimizeRequested` | ID. The compositor decides when to hide and restore it. |
| `OutputAdded`, `OutputChanged`, `OutputRemoved` | Stable output ID |
| `Rescan`, `NoEvent` | Recover from overflow, or stop draining an empty queue. |

The queue retains the newest 256 events. On `Rescan`, rebuild any retained
window and output lists and revalidate actions. `way.toplevels` writes
mapped top-level IDs in back-to-front order, including offscreen windows.
Supply storage for `way.MAX_WINDOWS` IDs. A short slice returns −1 and stays
unchanged. `way.tree` exposes one root with its mapped descendants and their
root-relative coordinates in paint order.

A dialog can name another top-level as its parent. `transient_for` holds
that top-level's ID or 0. The dialog has its own view and stacking position.
`parent_id` describes a popup or subsurface within one view.

## Handle shell requests

This small policy accepts moves and fullscreen on the primary output.
It declines maximize by replying with the current configuration. See
[the floating example](../examples/vulkan/seat.jhp) for resizing and
[the overview](../examples/overview/session.jhp) for tiling and selection.

```jihoop
import jway as way

fn requests(s: *way.Server) {
    while true {
        match way.next_event(s) {
            way.NoEvent => { break }
            way.MoveRequested(id, serial) => {
                way.start_move(way.window(s, id), serial);
            }
            way.FullscreenRequested(id, on) => {
                let w = way.window(s, id)
                if w != null {
                    if w.fullscreen == on { way.respond(w) }
                    else { way.fullscreen(w, on) }
                }
            }
            way.MaximizeRequested(id, _) => { way.respond(way.window(s, id)); }
            _ => {}
        }
    }
}
```

`way.start_move` checks that the press is still active. Use
`way.can_grab(w, serial)` for a custom move or resize. A matching request
can become stale when the release arrives in the same dispatch.

`way.resize` accepts logical dimensions within the client limits. The client
commits `min_w`, `min_h`, `max_w` and `max_h` with the surface.
`way.fullscreen_on` and `way.maximize_on` select an output. The shorter
`way.fullscreen` and `way.maximize` use output 1. When declining a request
or keeping the same state, use `way.respond`. The first empty commit always
triggers the initial configure.

Keep displaying the last committed buffer while waiting. Compare the
window's `requested_serial`, `acked_serial` and `committed_serial` by
equality. An [acknowledgement](https://wayland.app/protocols/xdg-shell#xdg_surface:request:ack_configure)
consumes earlier pending requests. The next commit applies the acknowledged
serial, even if the client keeps its old buffer. `frame` tracks source
updates and `commits` counts applied commits including changes to state
or callbacks alone.

There are 32 outstanding configure slots per window. A refused resize can
be retried after an acknowledgement. During a drag, remember just the latest
desired size and send it after the previous one commits. To anchor a left
or top edge, adjust the position using the actual newly committed size.
Output changes automatically coalesce pending fullscreen and maximized sizes.

## Route input

Use the [last presented frame](scene.md) to pick a surface. Set
`way.pointer_focus_at(w, x, y)` with local coordinates and forward motion
with `way.motion`. During a compositor move use `way.motion_at` with desktop
coordinates. Keep the pressed occurrence until the last button is released.
`way.clear_pointer` cancels the pointer grab.

With automatic focus, a newly mapped top-level receives the keyboard.
If any pointer button is down, the original surface keeps the pointer
so it can receive motion, scrolling and releases. The left press serial
still controls window moves. Once all buttons are up, pick a new target
using the current scene.

`way.keyboard_focus(way.toplevel(w))` changes the keyboard target and
`way.raise(way.toplevel(w))` changes stacking. Hover can leave both alone.
`way.clear_keyboard` clears only keyboard and text input. `way.blur` clears
both targets. For simple top-level click handling, `way.focus` combines
focus with raising a newly selected top-level.

When focus moves directly between windows, `wl_keyboard.enter` lists the
keys still held on the seat. A modifiers event follows. Release those
keys on the new target, even if the client has yet to bind its keyboard.
The previous client's preedit and input serials expire on leave. Call
`way.clear_keyboard` or `way.blur` to reset held keys when the compositor
loses input from its host.

An explicit popup grab puts its ID in `server.popup_grab`. The grabbing
popup owns keyboard focus. Pointer focus can move within the same client.
Use `way.dismiss_popup` to dismiss one menu and its descendants or
`way.dismiss_grab` for the entire chain on Escape or an outside click.
The innermost popup closes first. Each mapped parent regains keyboard
focus with any keys still held. A subsurface accepts pointer input and
shares the top-level's keyboard policy.

Run `jihoop -C jway test policy roles seat` to check these transitions
with private clients.

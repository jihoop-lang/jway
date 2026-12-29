# Arrange windows in Overview

Run a small Wayland desktop inside a window. The clock, palette and note
below are three independent clients. Open **Overview** and watch the second
hand move while you search or rearrange windows.

![A live clock and palette on workspace 1, a note on workspace 2 and an empty third workspace](@/overview.png)

## Start the desktop

Use a Linux Wayland session with a Vulkan driver and `libxkbcommon.so.0`.
Mesa lavapipe works without a GPU. If you downloaded the
[jway-overview archive](https://github.com/jihoop-lang/jway/releases/tag/v1.0.0),
keep `assets` next to `bin` and run `bin/jway-overview`.

To build from a jway checkout, use Git and
[Jihoop 0.26.0 or newer](https://jihoop-lang.github.io/jihoop/#install).
The build stages Jihoop Gori and its license from the locked GUI package
in `out/overview/assets`.

```sh
jihoop -C examples/overview fetch --locked
jihoop build --offline overview
out/overview/bin/jway-overview --version
out/overview/bin/jway-overview
```

The version command prints `jway-overview 1.0.0`. With no arguments the
desktop opens in Overview. Click **World clock** to work in workspace 1.
Click the dial to switch between UTC and Seoul time. In **Palette**, choose
a swatch and press **Enter** to copy its color. Open **Quick note** and
press **Ctrl+V** to paste it. The note lives only in memory.

## Find a window

Press **Super+Space** or click **Overview**. Start typing `note`. The title
area becomes an editable field on the first character or click. It accepts
Hangul composition and searches both the title and application ID. Matching
ignores case and treats canonically equivalent Unicode text alike.

Use **Up**, **Down**, **Tab** or **Shift+Tab** to select a result. The
keyboard stays in the search field until you press **Enter** or click a
window. **Ctrl+U** clears the query. **Esc** returns without choosing a
result. If the parent desktop reserves a shortcut, use the numbered tabs
and the buttons at the top of the window.

## Try a split

1. Drag **Quick note** toward the right edge of the clock. The mint area
   marks its destination and shows the proposed width and height in logical
   pixels. The neighboring window shows how much space it would keep.
2. Press **Esc** while holding the button. Both windows return to their
   original positions. The clients received no resize requests.
3. Drag again and release to commit the split. The nearest edge selects
   left, right, top or bottom. Drop onto workspace 3 to move the window
   there instead.

![A live note over a proposed 274 by 650 split beside the clock](@/overview-drag.png)

Overview keeps each client's last buffer centered at its original aspect
ratio while it waits for the new size. You can continue using other windows
while a slow client responds. Click a workspace number to open it.

| Action | Shortcut or gesture |
| --- | --- |
| Open or leave Overview | Super+Space |
| Switch workspace | Super+1, Super+2 or Super+3 |
| Move the active or selected window and follow it | Super+Shift+1, 2 or 3 |
| Toggle the current workspace between tiled and floating | Super+F or the Tiled / Floating button |
| Move a floating window outside Overview | Hold Super and drag with the left button |
| Resize a floating window from the lower right | Hold Super and drag with the right button |
| Ask the selected or active window to close | Super+Q |
| Inspect live frame changes | Super+I |
| Pause and replay recent layouts | Super+R |

Each workspace remembers its split tree and floating positions. Returning
to tiled mode restores the splits. Closing the desktop asks all clients to
close first, so editors can show a save prompt. **Esc** cancels the pending
desktop close. Closing again disconnects clients that are still running.

## Run your own clients

Pass one command after `--`. Each argument reaches the program separately.
For example, with jterm on your PATH, run the following from the checkout.

```sh
out/overview/bin/jway-overview --size 1280 800 -- jterm
```

The desktop creates a private runtime directory, starts the client and
returns its exit status. The child environment redirects display connections.
The process still runs with your normal file permissions.

Use `--socket` with a new absolute path under your private runtime directory
to keep the desktop open while clients come and go. Add `--demo` to include
the three examples. Run this command in the first terminal.

```sh
out/overview/bin/jway-overview --socket "$XDG_RUNTIME_DIR/jway-lab"
```

Run each client in another terminal. These commands apply the display
setting to one process at a time.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$XDG_RUNTIME_DIR/jway-lab" jterm
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$XDG_RUNTIME_DIR/jway-lab" jem --safe-mode
```

You can also launch a single example with `jway-overview --sample clock`,
`--sample palette` or `--sample note`. For a Jihoop launcher,
`jway.launch.environment(arena, entries, runtime, display)` builds a child
environment for an absolute private runtime directory and a relative socket
name or absolute socket path. Assign the result to the command's `env` after
checking for null. The result borrows unrelated entries from the caller.

## Inspect a frame

Press **Super+I** while the clock is visible. The orange highlight shows
where a client changed the scene. On a normal tick the second hand and
blinking separator change. A minute change can update the entire clock.

![Inspector showing surface IDs, damage around the second hand and a map of the prior buffer repair](@/overview-inspect.png)

The panel reports the number of pending configurations, logical damage
area, SHM texture upload bytes and the surface ID and local position under
the pointer. **Prior draw** measures the previous clear through present.
**Prior repair** counts the physical pixels redrawn in that output buffer.
The blue inset shows those rectangles when there is room. A reused buffer
can need repairs from several frames, even for a small visible change.

Press **Super+R** to pause the last 180 presented layouts. **Left** and
**Right** step through frames. **Home** and **End** jump to either end.
Drag the timeline or press **Space** to play or pause. Long idle gaps are
shortened. **Esc** resumes the live desktop. Replay draws recorded geometry,
including the proposed drop area, without sending input to clients.

### Save a trace

```sh
out/overview/bin/jway-overview --trace "$XDG_RUNTIME_DIR/overview.jsonl"
```

On exit the desktop writes the retained frames to a new private file, one
JSON object per line. Choose a fresh path each time. Existing files are
preserved. The trace omits pixels, titles, application names, key values,
search text and clipboard contents. It does include pointer positions.

| Fields | Meaning |
| --- | --- |
| `frame`, `ms`, `action` | Presentation number, milliseconds since the oldest retained frame and compositor action |
| `desk`, `overview`, `focus`, `target`, `hit` | Workspace number, overview state, keyboard focus, interaction target and surface under the pointer. Zero means no surface |
| `size`, `pointer`, `damage` | Logical output size, pointer coordinates and scene changes |
| `layers` | Clipped rectangles in paint order. Each row contains surface ID, root ID, buffer frame, x, y, width and height |
| `destination`, `anchor`, `slot` | Workspace, neighboring window and proposed logical bounds during a valid drop preview |
| `pixels`, `visible`, `repair` | Physical output size, visible changes and actual buffer repairs, including desktop controls |
| `upload_bytes`, `render_pixels`, `draw_us`, `pending` | Texture upload bytes, redrawn physical pixels, draw time in microseconds and pending client count |

Rectangles use `[x, y, width, height]`. The
[example source](https://github.com/jihoop-lang/jway/tree/main/examples/overview)
keeps the split tree and input policy separate from
[the server](server.md). To exercise the desktop on a temporary private
display, run `jihoop test --offline overview/launch overview/desktop overview/input overview/delayed`
after fetching the example's dependencies.

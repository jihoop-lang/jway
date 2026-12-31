# Compose Jihoox applications

The [Jihoox](https://github.com/jihoop-lang/jihoox) backend uses one
direct child per window. The child draws into its own memory, then sends
the changed pixels to its parent. The compositor chooses placement,
input routing and presentation. You can test it without a screen.

## Run two clients

Use Jihoop 0.30.0 or later with sibling checkouts of jway and Jihoox.
From their parent directory, prepare the SDK and run the host tests.

```sh
jihoop -C jihoox build sdk --offline
export JIHOOP_LIB="$PWD/jihoox/out/sdk/lib"
jihoop -C jway test --offline -O3 jihoox
jihoop -C jway build --offline --target jihoox -O3 --static-safety \
  examples/jihoox.jhp -o out/check-jway
unset JIHOOP_LIB
```

Copy `jway/out/check-jway` into a fresh Jihoox checkout at
`root/bin/check-jway` before building the boot volume. The guest makes
programs under `/bin` executable. At its prompt run the example.

```text
jihoox> jihoox.run("/bin/check-jway")
Two Jihoox surfaces verified
Checked resize, focus, one-pixel damage and both exits
```

The [example](https://github.com/jihoop-lang/jway/blob/main/examples/jihoox.jhp)
starts two copies of itself. It checks both titles and every pixel, resizes
one client to 1024 by 768, then sends a key to the other. The next update
changes a single pixel. Both clients receive a close request and exit.

## Drive the compositor

Import `jway.jihoox as way`. Allocate a zeroed `way.Surface` at a stable
address for each child and keep its `std.process.Child` handle. Start it
with `way.start(ctx, surface, child, words, width, height)`. For an
existing child, use `way.attach(surface, pid, width, height)` instead.
The parent sends the initial size. A client using `jihoox.window` or
`gui.jihoox` automatically accepts it.

Call `way.dispatch(surface)` for each live client. Each call flushes one
queued event and accepts at most one incoming packet, so a long upload
leaves time to service the other windows.

| Result | What to do |
| --- | --- |
| 0 | Poll other clients and input. |
| `way.TITLE` | Read `way.title(surface)` while the stored name is valid. |
| `way.PROGRESS` | Continue polling. If idle, use a short `way.wait(surface, ms)` to wait for the next strip. |
| `way.FRAME` | Composite `surface.pixels` using `surface.width` as stride and `way.damage(surface)` as the changed rectangle. |
| Negative | Retire that client. Reap the child and call `way.detach(surface)` to release its buffers. |

Only a complete frame becomes visible. Borrow pixels until the next
dispatch or detach. A pending resize keeps the last complete frame.
Updates for an earlier size cannot enter the new frame.

## Send input and resize

Use `way.focus(surface, active)` and `way.input(surface, event)`.
Translate pointer positions into client coordinates first. Call
`way.configure(surface, width, height)` to change the size. Each dimension
is at most 4096 pixels and the total area is at most 4096 × 2160.
`way.close(surface)` asks the app to close. An editor can keep running
while it asks the user to save. Keep dispatching until it exits.

The queue holds 128 events. Consecutive motion can be combined while key,
button and wheel events retain their order. On `link.AGAIN` service the
queue and retry the unaccepted event. Apply a bounded policy for a stalled
client. `detach` releases surface memory only. Terminate or wait for the
process separately. The SDK uses 64 KiB packets with a 64-byte header and
complete rows of 32-bit pixels. All window logic stays in user space.

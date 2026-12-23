# Working on jway

Read the [workspace guide](../.github/AGENTS.md) and [README](README.md).
Keep the server in Jihoop with no C compiler, libwayland, wlroots or device
access required for the shared-memory path. Use libjihoop.socket and
std.socket_stream for transport. Keep window policy in the caller. Bound
message lengths, buffer extents, descriptor queues and waits. A client
failure must leave other clients usable. The server owns accepted clients,
queued descriptors and snapshots until they are explicitly retired.

Keep automated input on the private server created for that test. Never
select a default display. Keep the Script controller separate from Wayland
client connections. Test the public API through jbuild, including error
paths. From the workspace root use `jbuild -C jway build`,
`jbuild -C jway test --list` and `jbuild -C jway test GROUP/CASE`.
Check a relevant consumer in gui or jterm. Keep both READMEs in sync.

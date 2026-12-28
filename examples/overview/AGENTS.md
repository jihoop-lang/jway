# jway Overview

Follow the [workspace guide](../../../.github/AGENTS.md) and the
[jway instructions](../../AGENTS.md).

This optional application combines gui and jway. Keep workspace policy,
shortcuts and demo content here. Shared scene traversal and damage belong
in jway. Use gui.widgets for text input and animation timing. Project
pointer coordinates through the last presented scene and resolve stable
window IDs again after dispatch. Configure clients from the committed
layout only. The trace must never retain titles, search text, key values
or client pixels.

From this directory, run `jihoop fetch --locked`, then choose the affected
group from `jihoop test --groups`. The split tree, search, launch and replay
cases run without a display. From the jway root, `jihoop build overview`
stages the program and fonts. Use `jihoop test overview/desktop` for a
private Vulkan session, `overview/delayed` for slow clients, `overview/input`
for clipboard and IME routing and `overview/launch` for the executable interface.

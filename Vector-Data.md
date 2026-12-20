## What is a Vector?
A **vector** is a small bundle of data that Interstellar blocks can send to each other. It’s used for information that doesn’t fit well into normal redstone (coordinates, time, labels, targets, etc.).

Instead of an infinite list, a vector is a **fixed-width bundle of 6 named slots**:

- `X`, `Y`, `Z`, `W`, `A`, `B` (6 slots total)

Each slot can be:
- a **number** (e.g. `142.5`)
- **text** (e.g. a clock timestamp)
- **empty**

This makes vectors easy to visualize in UIs and on blocks (like a small set of labeled channels), while still being flexible. If you need to log lots of values over time, you can send/update values and record them row-by-row (for example with a Graph Writer on a redstone pulse).

## How Vector Data Works (Fundamental Behavior)
Vector transmission is **state-based** (not a one-shot “pulse-only” message system).

- **Current state:** A source block publishes its current vector state.
- **Updates on change:** When that state changes, it sends an update.
- **Immediate sync:** Carriers/links cache the latest known state, so newly placed or newly connected receivers get the current state immediately (no polling loop needed).
- **Sparse updates:** Only populated (non-empty) slots are included in a payload. Receivers apply the slots that are present.
- **Source-addressed:** Every payload includes a source ID (a persistent identity for the emitting block/item source). Receivers can distinguish values from different sources and merge/filter by **source + slot**.
- **Removal vs unload:** If a source block is broken/removed, it sends an explicit clear state so receivers can remove that source’s data. Chunk unload does **not** clear state.

In practice, this means multiple machines can share the same network without overwriting each other’s channels as long as receivers are mapped to the intended source/slot.

## Transmission Methods

### Wired (Electrical Network)
Vector data can travel through Interstellar electrical connector/wire networks.

- Vector transport is separate from electrical power transfer.
- Connectors/cache nodes relay vector state updates across the wire graph.
- Adjacent vector-capable blocks can also exchange states directly on contact (sided endpoint delivery).

### Wireless (Vector Link)
The **Vector Link** works like a Create Redstone Link, but for vector data.

- **Modes:** Transmitter and Receiver (toggle/switch mode just like a redstone link-style workflow).
- **Frequency:** Set by 2 item inputs (frequency pair).
- **Transmitter mode:** Receives vector state updates from adjacent blocks/wires and forwards them wirelessly on its frequency.
- **Receiver mode:** Receives wireless vector states and outputs them to adjacent blocks/wires.
- Wireless links also cache/replay last known states so receivers can sync immediately when placed/loaded.

## Common Vector Blocks

### Vector Store
A storage/buffer block for vectors.

- Stores a 6-slot vector (`X–B`).
- Can be edited manually in its UI.
- Receives input-side vector states (back side) with per-slot mapping:
  - choose which **source** a slot listens to
  - choose which input **slot** maps into the local slot
- Manual player edits are treated as manual cached data; when an input-side update is received, the manual override is cleared and the stored value follows the current mapped input state.
- Emits its stored vector on a **redstone rising edge** (front side).

### Graph Writer
A recorder block for charting/logging vector values.

- Receives vector states and maps vector slots to graph columns.
- Buffers the latest mapped values.
- Writes/commits a row to the inserted graph sheet on a **redstone rising edge** (one row per pulse).
- State resyncs do not create fake rows by themselves; the rising edge is what commits.

### Graph reader
A block that reads a graph chart and returns the data in the form of vector signals.

### Telescope
Emits a sparse vector state when its aim changes:
- `X`: pointing X (yaw-based coordinate)
- `Y`: pointing Y (pitch-based coordinate)

### Cuckoo Clock (Create integration)
Emits time-related state periodically (when changed), including:
- `X`: human-readable timestamp (text)
- `Y`: fractional in-game day
- `Z`: integer day

### ~~Mechanical Servo (Skip for now)~~
Receives vector input and uses the `X` slot as its target angle (degrees).

## Display Integration (Create Display Link)
Interstellar blocks can expose display sources to Create’s **Display Link** system (for Display Boards, Nixie Tubes, signs, lecterns, etc.). For example, the Vector Store provides a display source so its stored vector can be shown as dynamic text through Create’s display network.
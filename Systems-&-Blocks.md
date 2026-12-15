
## Vector Transmission

A method for sending data (information) that couldn't otherwise be sent via redstone. Also useful for computational purposes.

- For the link: sender and receiver mode exactly like the redstone link.
- Specify the frequency with 2 item inputs.
- For wiring, connect electrical lines to send data.
- A display link is used to relay "display" information from a compatible block to a display board, lectern, nixie tubes, or sign. We can use it to allow a block to display dynamic text-based information.

### Vector as Fixed-Width Bundle

- Instead of infinite-length lists, treat a vector as a fixed-width bundle (like 4 or 6 numbered slots, labeled 1–6 or X, Y, Z, W / A, B, C, D).
- Minecraft-friendly: players can visually see all slots on a block's side, a Nixie Tube bank, or a Display Board without needing a scrollable array inspector GUI. If they need more data, they chain packets sequentially using a redstone pulse (just like the Graph Writer writes one row per pulse).

### Planned Vector Components

- Vector store: easy reading and writing of vector data.
- Vector link: analog of redstone link.
- Radar transceiver.
- Graph writer and graph reader.
- Vector servo.

## Vector Servo

- Specify angle using numerical (vector) data.
- Optionally specify the angle using redstone.

## Frequency Filter / Frequency Hub

Goal: wireless signals without endless frequency searching and collision issues. Drive-by-wire style where signals point to a central hub.

### Frequency Filter (Item)

- The frequency hub can produce a frequency filter.
- Contains a UUID for the ship.
- The ship UUID is linked to the frequency hub; the frequency hub can change the ship UUID of all frequency filters produced by the hub.
- We can only change this by rotating the UUID for all frequency filters on the frequency hub.
- Contains a name for the specific frequency (e.g., "Ship thrusters" or "Ship pan X") — a human-readable ID for a redstone link.

### Frequency Hub

- Contains a list of all frequency filter names registered within the system.
- Each frequency filter name maps to a redstone frequency filter ship UUID.
- If we change the frequency ship UUID in the hub, it will rearrange it on all redstone links registered within the frequency hub.

## Thrusters

- Rocket thruster (added).
- RCS thruster (added).
- Regular thruster (no oxygen requirement).

### Thruster Tank

- A dual-chambered tank that takes in oxygen and fuel, for easy access to thrusters.
- Added because we need a way to increase thruster size/capacity without adding more thrusters.

## Power System

- The power system will use string-able wire.
- **Generator (magnetic coils):** Converts rotational force into power. More = more power. Model is the size of a small water wheel, and can be scaled up by using generator wheel and magnets.
- **Electromagnetic motor:** Converts power to rotational force.
- Remove Tesla coil.
- Copper wire.
- Add insulated gold cable.
- A new engine that runs off of fuel (repurpose the engine in the base mod for this purpose).

## Movement in Zero Gravity

### Magnetic Boots

- Allows you to walk on any surface in zero gravity.
- Balance constraints:
  - You can't just walk up walls; they only work on iron blocks / ship materials.
  - You have to jump to reach the next block, which requires you to lift off the ground. On Earth, trying to do this would instantly make you fall, so they only work in zero gravity.

## Notes / Cleanup

- Remove manual planet textures for the cubemap and make fallback texture easier.
- Add radar block and radar sender/receiver.
- Add functionality for radar to retrieve planetary distances.
- Add functionality for radar to do what the observatory will do in terms of getting space atlases.
- Add more metal blocks.

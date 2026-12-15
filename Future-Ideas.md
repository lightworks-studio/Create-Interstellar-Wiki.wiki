
These are long-term ideas, not committed public-beta scope.

## FTL Travel

Note: this is a long way away, so no promises on what FTL will actually look like.

- Core concept: relocate FTL warp infrastructure from ships to ground-based facilities to improve scaling and design for small and large vessels.

### Warp Facility (Site Systems)

- **Warp Core:** Multiblock structure.
- **Supercomputers:** Vault-style multiblock structures (3x3) used to calculate warp coordinates, routes, and system upgrades.
- **Satellite Dishes:** Multiblock arrays that locate ships and destinations. More dishes increase range.
- Wirelessly transmits exotic matter and warp data to the ship.
- **Satellite:** Orbital launcher item to further boost max jump range.

### Ship Systems & Engines

- Small: 3-block machine (receiver, engulfer, antenna), 64 RPM, for ships <= 1 (TBD).
- Players stepping off the ship during warp experience zero gravity and gradual health loss.

### Warp Destinations

- Jump in a set directional vector.
- Or travel to saved warp stations (minor structures).

## Computers

Goal: make the components necessary for a Turing-complete computer, without introducing programming languages, GUIs, or overwhelming the player.

### Approach

- Create-style board serves as the programming instructions (similar to Create 6 boards where stock links can be connected to direct flow of items).
- Direct the flow of information in vector links or wired switches.
- Copper wires transmit numerical data as well as power.
- Vector links can wirelessly send numerical lists, effectively allowing booleans, numbers, and strings.
- Redstone natively represents 0-1 numerical data.
- Blocks can convert redstone signals to numerical data and vice versa.
- Special blocks can read and write to books and convert string data to numerical data and vice versa.
- Items can be read and written to in limited ways, allowing more information to be transmitted as books and libraries. Books are essentially the tapes of computers.

### Building Blocks

- **Telegraph line:** Encodes or reads wire data to a vector.
- **Math nodes:** Adder, subtractor, multiplier, divider, modulo, compare (<>=).
- **Comparison / logic nodes:** AND, OR, XOR gates, PNP switches.
- **Vector math / aggregation helpers:** Dot/cross/delta between two position/angle vectors, min/max/average across a vector or streamed values, or clamp/deadzone (great for filtering noisy telescope/radar sightings).
- **Trig / angle helpers (optional):** Simple angle-difference or sin/cos/atan helpers to avoid reinventing series approximations on tape.
- **Vector store functions:** Move left, move right, get index, get value, set value, transmit vector, receive vector.

### Data Management

- **Row / slice / bulk transfer:** Let a vector store or vector link move or read whole tuples/rows (like `[t, angle, dist]`) at once, or jump/index directly when needed rather than only stepping 1 cell per tick.
- **Book / chart bulk read-write:** Since books act as tapes and graph charts hold observation rows, let specialized blocks stream a row or whole entry cleanly into a vector instead of reading character-by-character or cell-by-cell.
- **Named / tagged channels or slots:** Letting vector links or board routes label values (e.g., time, angle, distance, anchor) keeps multi-step orbital math readable on the board without wiring spaghetti.

### Data Flow

- **Conditional gates / branching on the board:** Direct "if condition is true, route vector link / fire pulse along Path A instead of Path B" so loops and early-exits (like "loop detected!" or "out of range") are one board step.

### Dedicated Domain Blocks

- Keep Star Map / Orbital Trajectory Table, Flight Path Computer, and Interplanetary Navigator as specialized machines that consume processed data and handle heavy multi-body/trajectory lifting — while the general-purpose computer handles custom logic, filtering, custom charts, and glue between contraptions.

### Instruction Saving / Abstraction

- There is a way to save the board program as a tape, read it (it will look like assembly hieroglyphics but technically editable), and make it back into a board if desired.
- We can compactify board layouts to a single tape reader, and abstract pieces of programs onto tapes.

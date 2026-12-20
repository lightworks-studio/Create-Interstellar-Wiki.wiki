
**Visit the [To-Do Board (Github)](https://github.com/orgs/lightworks-studio/projects/4).** It is where all our specific tasks are created and assigned. 

Generally, Everything we work on falls under these main categories: 

### 1. Gameplay Systems
  * Observation & Navigation
  * Rocket Hardware & Propulsion
  * Flight, Orbiting & Landing
  * Life Support & Survival
### 2. Core Simulation & Engineering (Under the Hood)
  * Physics, Sublevels & Flight Reliability
### 3. Progression (Why You Fly)
  * Planets, Lore & Exploration
  * Space Infrastructure & Logistics
  * Progression, Pacing & Ecosystem Integration
  * Failure Modes & Diagnostics
### 4. Visuals & Aesthetics

---

---

## Unsolved design problems
- [ ] How to switch off vector signals, signal switch?
  - [ ] Low priority
- [ ] Revisit progression, to ensure we can properly gate planets in a satisfactory way
  - [ ] Low priority, Wait until After implementing other systems
- [ ] What to do with block variants that we are removing (aridion steel, tungsten?)
  - [ ] High priority, We want to keep the cool textures, but not include useless metal blocks that don't do anything.
- [ ] How to style vector data to make it feel create centered
  - [ ] Low priority, aesthetic issue, not functional one.
- [ ] Decide what to do when the player loses their ship in deep space!

## Reliability / Bugs

* [ ] Ensure all endpoints (e.g., RCS thrusters) work with the **Kinetic Solver**
* [ ] Fix **Kinetic Solver** cheat force so it only applies when the ship actually has the endpoints to do so
* [ ] Gravity / orbiting of planets within the universe
* [ ] Orbital mechanics
* [ ] Foolproof vector data (fix bugs)

---

### Progression, Pacing & Ecosystem Integration
* [ ] **Revisit Progression *(Low Priority — after other systems are implemented)*:** Properly gate planets in a satisfying way without relying on bloat metal variants or heat burn-up mechanics

### Computing Information
* [X] **Frequency Hub & Frequency Filter** (drive-by-wire style wireless signals without collision/searching)
  * [X] **Frequency Filter (Item):** Stores ship UUID (linked to hub) + human-readable frequency name (e.g., *"Ship thrusters"*, *"Ship pan X"*)
  * [X] **Frequency Hub:** Tracks all registered filter names, maps each to the ship UUID, and rearranges all registered redstone links when the UUID is rotated

#### Vector Data
* [X] **Vector Links** (wireless Transmitter/Receiver using 2-item frequency pair, with last-known-state caching)
* [X] **Vector Blocks** (6-slot bundle: `X, Y, Z, W, A, B`; state-based, sparse, source-addressed)
* [X] **Vector Store:** 6-slot buffer with manual UI edits (cleared on incoming update), per-slot source/slot mapping on input side, emits on redstone rising edge, Display Link source
  * [ ] Polishing of vector store UI and behavior
* [X] **Graph Writer:** Maps vector slots to graph columns, buffers latest values, appends a row to the inserted graph chart on redstone rising edge
  * [ ] Polishing of UI and behavior
* [ ] **Graph Reader** Reads graphs
* [ ] **Create Display Link Integration:** Expose dynamic vector data to Display Boards, Nixie Tubes, signs, and lecterns
* [ ] Handle **Vector Data** edge cases and bugs

### Observation & Navigation
* [X] **Sextant & Astronomy Table** (gathering **Orbital Charts** with paper/books/ink + Orbit graph)
* [X] **Telescope**
  * [X] Emit sparse `X` (yaw) / `Y` (pitch) vector on aim change
  * [X] Objectify outputted coordinates to literal position (invariant of sextant reference offset)

* [X] **Sextant**
  * [ ] Bind to **Flight Director**, **Telescope**, or **Vector Link** (3D `X,Y,Z` = exact target; 2D `X,Y` = sky direction)
  * [X] Spyglass-style view with directional arrow to target
  * [X] Select one or more planetary bodies from an **Almanac** in inventory (require 3+ static bodies for accurate telescope reading)

* [X] **Almanac (Item):** Bind multiple **Orbital Charts** (Earth/Home, Sun, target planets, and telescope-only moons)
* [X] **Graph Charts:**
  * [ ] Visual update to graph charts

### Rocket Hardware & Propulsion
* [X] Replace current thruster blocks with modular, steam-engine-style thrust assembly *(requires combustion size, nozzle size, fuel supply, oxygen supply)*
  * [X] **Combustion Chamber:** Multi-block (`1x1`, `2x2`, `3x3`, tiltable), fuel/O₂ input on top/sides, redstone on/off thrust control
  * [X] **Wide-Cone Nozzle:** Multi-block, primarily for rocket engines (must connect directly to combustion chamber)
  * [ ] **Narrow-Cone Nozzle:** Multi-block, primarily for jet engines
  * [X] **Liquid Hose:** Fuel transfer between simulated contraptions without tanks/docking connectors
  * [X] Remove **Thruster Tank** *(originally added for dual-chamber O₂/fuel capacity)*

### Flight, Orbiting & Landing
* [X] **Kinetic Solver** (specify target orientation/position; moves connected endpoints to reach it)
* [X] **Flight Director**
* [X] **Auto-Landing Station** (controls Kinetic Solver for safe planetary landing)
* [X] **Flight Director** (takes Sextant target, drives Kinetic Solver around obstacles, sends redstone pulse near target to trigger landing circuits)
* [X] **Sextant Tracker** (supplies Sextant target orientation; defaults to block facing direction if empty)
* [ ] **Update Gimbal sensor** to tell us the gravity of planets nearby.

### Life Support & Survival
* [ ] Zero-gravity maneuverability
* [ ] **Magnetic Boots** (walk on iron/ship materials in 0G only; jumping lifts off)
* [ ] Player tilting?

### Planets, Lore & Exploration
* [X] Add biomes to **Mars (Aridion)**
* [ ] Add biomes to **Venus (Caldera)**
* [ ] Add biomes to **Mercury (Lithon)** *(has a ring)*
* [ ] Design and start worldgen on **Caelum-4b** *(the water planet)*

### Visuals & Aesthetics
* [ ] **Iron Sheetmetal:** Easier to craft than titanium, lightweight (for large aircraft), dyeable any color
* [ ] **Design problem — Removed Block Variants:** Decide what to do with **Aridion Steel**, **Tungsten**, **Titanium** pillars, planetary pillars, and chiseled blocks
* [ ] **Style Vector Data *(Low Priority)*:** Make vector visuals feel more Create-centered

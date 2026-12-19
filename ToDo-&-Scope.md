
**Visit the [To-Do Board (Github)](https://github.com/orgs/lightworks-studio/projects/4).** It is where all our specific tasks are created and assigned. 

Generally, Everything we work on falls under these main categories: 

### 1. Gameplay Systems (The Craft & The Journey)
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

---

### Physics, Sublevels & Flight Reliability

* [ ] Ensure all endpoints (e.g., RCS thrusters) work with the **Kinetic Solver**
* [ ] Fix **Kinetic Solver** cheat force so it only applies when the ship actually has the endpoints to do so
* [ ] Gravity / orbiting of planets within the universe
* [ ] Orbital mechanics

### Computing Information
* [ ] **Frequency Hub & Frequency Filter** (drive-by-wire style wireless signals without collision/searching)
  * [ ] **Frequency Filter (Item):** Stores ship UUID (linked to hub) + human-readable frequency name (e.g., *"Ship thrusters"*, *"Ship pan X"*)
  * [ ] **Frequency Hub:** Tracks all registered filter names, maps each to the ship UUID, and rearranges all registered redstone links when the UUID is rotated


* [X] **Vector Links** (wireless Transmitter/Receiver using 2-item frequency pair, with last-known-state caching)
* [X] **Vector Blocks** (6-slot bundle: `X, Y, Z, W, A, B`; state-based, sparse, source-addressed)
* [X] **Vector Store:** 6-slot buffer with manual UI edits (cleared on incoming update), per-slot source/slot mapping on input side, emits on redstone rising edge, Display Link source
  * [ ] Polishing of vector store UI and behavior
* [X] **Graph Writer:** Maps vector slots to graph columns, buffers latest values, appends a row to the inserted graph chart on redstone rising edge
  * [ ] Polishing of UI and behavior
* [ ] **Graph Reader** Reads graphs
* [ ] **Create Display Link Integration:** Expose dynamic vector data to Display Boards, Nixie Tubes, signs, and lecterns

### Observation & Navigation

* [X] **Sextant & Astronomy Table** (gathering **Orbital Charts** with paper/books/ink + Orbit graph)
* [X] **Telescope**
  * [X] Emit sparse `X` (yaw) / `Y` (pitch) vector on aim change
  * [X] Objectify outputted coordinates to literal position (invariant of sextant reference offset)

* [X] **Sextant**
  * [ ] Bind to **Interplanetary Navigator**, **Telescope**, or **Vector Link** (3D `X,Y,Z` = exact target; 2D `X,Y` = sky direction)
  * [X] Spyglass-style view with directional arrow to target
  * [X] Select one or more planetary bodies from an **Almanac** in inventory (require 3+ static bodies for accurate telescope reading)

* [X] **Almanac (Item):** Bind multiple **Orbital Charts** (Earth/Home, Sun, target planets, and telescope-only moons)
* [X] **Graph Charts:**
  * [ ] Visual update to graph charts

### Rocket Hardware & Propulsion

* [ ] Replace current thruster blocks with modular, steam-engine-style thrust assembly *(requires combustion size, nozzle size, fuel supply, oxygen supply)*
  * [ ] **Combustion Chamber:** Multi-block (`1x1`, `2x2`, `3x3`, tiltable), fuel/O₂ input on top/sides, redstone on/off thrust control
  * [ ] **Wide-Cone Nozzle:** Multi-block, primarily for rocket engines (must connect directly to combustion chamber)
  * [ ] **Narrow-Cone Nozzle:** Multi-block, primarily for jet engines
  * [ ] **Liquid Hose:** Fuel transfer between simulated contraptions without tanks/docking connectors
  * [ ] Remove **Thruster Tank** *(originally added for dual-chamber O₂/fuel capacity)*

### Flight, Orbiting & Landing

* [X] **Kinetic Solver** (specify target orientation/position; moves connected endpoints to reach it)
* [X] **Interplanetary Navigator**
* [X] **Auto-Landing Station** (controls Kinetic Solver for safe planetary landing)
* [ ] **Flight Director** (takes Sextant target, drives Kinetic Solver around obstacles, sends redstone pulse near target to trigger landing circuits)
* [ ] **Sextant Tracker** (supplies Sextant target orientation; defaults to block facing direction if empty)
* [ ] **Accelerometer** (reports angular & linear velocity in vector data and redstone)
* [ ] **Gravity Sensor** (hook to Vector Link to report gravity vector & magnitude; needed because Aeronautics gimbal sensor only places downwards)

### Life Support & Survival

* [ ] Zero-gravity maneuverability
* [ ] **Magnetic Boots** (walk on iron/ship materials in 0G only; jumping lifts off)
* [ ] Player tilting?

### Planets, Lore & Exploration

* [X] Add biomes to **Mars (Aridion)**
* [ ] Add biomes to **Venus (Caldera)**
* [ ] Add biomes to **Mercury (Lithon)** *(has a ring)*
* [ ] Design and start worldgen on **Caelum-4b** *(the water planet)*

### Progression, Pacing & Ecosystem Integration
* [ ] **Revisit Progression *(Low Priority — after other systems are implemented)*:** Properly gate planets in a satisfying way without relying on bloat metal variants or heat burn-up mechanics

# Visuals & Aesthetics
* [ ] **New Metal Blocks** *(Create: Steam 'n' Rails style)*
* [ ] **Iron Sheetmetal:** Easier to craft than titanium, lightweight (for large aircraft), dyeable any color
* [ ] **Design problem — Removed Block Variants:** Decide what to do with **Aridion Steel**, **Tungsten**, **Titanium** pillars, planetary pillars, and chiseled blocks
* [ ] **Style Vector Data *(Low Priority)*:** Make vector visuals feel more Create-centered

### Failure Modes & Diagnostics
* [ ] Handle **Vector Data** edge cases and bugs
* [ ] (Design problem:) Decide what to do when the player loses their ship in deep space!
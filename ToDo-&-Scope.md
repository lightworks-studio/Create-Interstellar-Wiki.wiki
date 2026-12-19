
**Visit the [To-Do Board (Github)](https://github.com/orgs/lightworks-studio/projects/4).** It is where all our specific tasks are created and assigned. 

Generally, Everything we work on falls under these main categories: 
* Core Simulation & Engineering (Under the Hood)
  * Physics, Sublevels & Flight Reliability
* Gameplay Systems (The Craft & The Journey)
  * Observation & Navigation
  * Rocket Hardware & Propulsion
  * Flight, Orbiting & Landing
  * Life Support & Survival
* Progression (Why You Fly)
  * Planets, Lore & Exploration
  * Space Infrastructure & Logistics
  * Progression, Pacing & Ecosystem Integration
* Visuals & Aesthetics
* Edge Cases
  * Failure Modes & Diagnostics

# To-Do
- [X] Remove redundant / useless block variants on all planets

  - [X] Moon
  - [X] Mars (Aridion)
  - [ ] Venus (Caldera)
  - [ ] Mercury (Lithon)  (has a ring)
  - [ ] **Caelum-4b (The water planet)**

# A system for discovering planets and finding trajectories to them.
  - [X] Sextant and astronomy table (gathering orbital charts)  
  - [X] Telescope

# A system for navigating space.
  - [X] Kinetic solver for easy maneuverability.
  - [X] Interplanetary navigator.
  - [X] Auto Lander
  - [ ] Sextant Tracker

# Misc
- [ ] Gravity / orbiting of planets within the universe.
  - [ ] Orbital mechanics
- [ ] Possibly, a system for easier maneuverability in zero gravity.
  - [ ] Magnetic boots?
  - [ ] Player tilting?
- [ ] New metal blocks! (Think create steam n rails) (SEE DESIGN DOCS)
- [ ] New thruster blocks, instead of the current ones we have (SEE DESIGN DOCS)
  - [ ] 2 Thruster nozzles
  - [ ] 1 Combustion chamber (remove thruster tank)

# Computing / Information
- [ ] New redstone link stuff for easier connectivity.
  - [ ] Frequency filter hub
  - [ ] Frequency filter item

### Vector data
- [X] Vector links
- [X] Vector blocks
  - [ ] Graph writer
  - [ ] Graph reader
  - [ ] Vector store

# Polishing of existing features
- [ ] ...
- [ ] Ensure all endpoints (RCS thruster) Work with kinetic solver
- [ ] Fix kinetic solver cheat force to work only when we have the endpoints to do so
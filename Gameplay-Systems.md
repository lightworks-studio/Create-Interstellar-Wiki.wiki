# What still needs to be planned?
- [ ] How to switch off vector signals, signal switch?
  - [ ] Low priority
- [ ] Revisit progression, to ensure we can properly gate planets in a satisfactory way
  - [ ] Low priority, Wait until After implementing other systems
- [ ] What to do with block variants that we are removing (aridion steel, tungsten?)
  - [ ] High priority, We want to keep the cool textures, but not include useless metal blocks that don't do anything.
- [ ] How to style vector data to make it feel create centered
  - [ ] Low priority, aesthetic issue, not functional one.

# Vector Data
See [[Vector Data]]

## Planned Vector Components
- Vector store: easy reading and writing of vector data.
- Vector link: analog of redstone link.
- Graph writer and graph reader.

# Frequency Filter / Frequency Hub
Goal: wireless signals without endless frequency searching and collision issues. Drive-by-wire style where signals point to a central hub.

## Frequency Filter (Item)
- The frequency hub can produce a frequency filter.
- Contains a UUID for the ship.
- The ship UUID is linked to the frequency hub; the frequency hub can change the ship UUID of all frequency filters produced by the hub.
- We can only change this by rotating the UUID for all frequency filters on the frequency hub.
- Contains a name for the specific frequency (e.g., "Ship thrusters" or "Ship pan X") — a human-readable ID for a redstone link.

## Frequency Hub
- Contains a list of all frequency filter names registered within the system.
- Each frequency filter name maps to a redstone frequency filter ship UUID.
- If we change the frequency ship UUID in the hub, it will rearrange it on all redstone links registered within the frequency hub.




# Thrusters
See [[Thrusters]]

### Thruster Tank
- A dual-chambered tank that takes in oxygen and fuel, for easy access to thrusters.
- Added because we need a way to increase thruster size/capacity without adding more thrusters.

# Kinetic solver

The kinetic solver is the block responsible for simplifying control of a spaceship, we specify  target orientation and position and the kinetic solver moves connected endpoints to reach that point,


# Flight Director
Takes as input, a sextant for a target. It controls a kinetic solver to move us to a target destination while avoiding obstacles.
- When we get close to the target, turn on a redstone pulse to signal whatever landing circuits we need to begin.  
   * We have an auto lander block which makes it easier for the player to safely land the ship on the planet. Or The player can build their own landing means easily using components provided to do so. 

### Proposal: Replace flight director with seated entity (Similar to mob train conductors)
Let's wait on this one until last, since A. the model/block took a lot of work to get right, and b. We want to be absolutely sure about this first. 

## Auto-Landing station
Controls the kinetic solver to land the ship safely on the planet
* This has a very narrow use case, and the only reason it exists is because it would be infeasible to safely land the ship in the same way.

## Sextant tracker 
  * We supply a sextant to give it a target orientation   
  * If we leave it empty, the target orientation is the direction of the block  

## Accelerometer   
  * Reports angular and linear velocity in vector data and redstone  

## Gravity sensor   
  * ~~We might be able to use a gimbal sensor block in aeronautics for this instead~~  
    * The gimbal sensor can only be placed downwards  
  * Hook a vector link to it to report the gravity vector and magnitude 


# Sextant
* You can look into it  
* We have the ability to select one or more planetary bodies.  
* You can only select planets if they are in an almanac (in inventory)  
  * What if the planet is too far to see with an almanac?  
    * We should be able to look at it through a telescope, and use almanac to find it again   
* Once it is calibrated, our calibration abilities are gone.  
* Bind it to an interplanetary navigator, telescope, OR vector link  
  * A telescopes UI coordinates are offset from sextant used, but outputted coordinates are objectified to literal position, invariant of sextant reference  
  * When said block outputs a 3d vector X,Y,Z. THe sextant's target matches it  
  * When said block outputs a 2D vector X,Y, the sextant matches it based on direction in the night sky  
* Once a sextant is bound, the only way to unbind it is via a grindstone  
* We can peer into a sextant like a spyglass and it will show us where the target is pointed (Arrow)  
* We can specify as many bodies as we want, but we need at least 3 static bodies for an accurate reading of a telescope.

# Telescope
* Requires a sextant to get precise coordinates from  
* We right click the telescope with the sextant in hand to open it with coordinates. If we aren’t holding a sextant in offhand or right hand, the coordinates will not show, and vector coordinate readings will simply be 0,0

# Graph charts
* We can make a standard graph chart  
* We need a special graph chart that has its column headers preset  
  * It automatically sets its name to the target planet being observed. If we point it at the sun, the target planet becomes the planet we are currently on.

## Graph writer
* Writes timeseries data to a graph chart
* Submit data via vector links
* Append to row using a redstone pulse

# ~Radar~
Save this one for later
* We have 2 variants. One for receiving and one for sending. We switch between them with a wrench.  
* We select a 2 item frequency for the item  
* It can emit redstone data if powered by redstone or vector data if supplied by vector information.  
* Receiving transceivers get the signal.  
* Any signal sent will return back to us if pointed at a planetary body   
* We need to do our own math to calculate the time we recorded that data.  
* We can use dishes to reflect and focus the signals towards a specific point or use antenna to broadcast the signal in all directions.

# Astronomy table
* Chart Orbit graph  
* Extra resources (Paper, books, or ink)  
* \= Solved Orbital Chart

# Almanac (item)
Allow multiple **Orbital Charts** (Earth/Home, Sun, target planets, and telescope-only moons) to be bound into an almanac.

# Magnetic boots  
  * Allows you to walk on any surface in zero gravity  
    * How to keep it balanced?  
      * You can't just walk up walls, they only work on iron blocks, ship materials  
        * You have to jump to reach the next block, which requires you to lift off the ground. On earth, trying to do this would instantly make you fall, so they only work in 0 gravity

# New metal blocks
see [[decorative blocks]]

# Fuel Powered Energy
* Fuel engine

# Electrical Energy
* Generator / Electric motor
* Electrical wires / connectors
* Electrical battery (Accumulator)

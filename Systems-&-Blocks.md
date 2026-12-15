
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


## Movement in Zero Gravity
### Magnetic Boots
- Allows you to walk on any surface in zero gravity.
- Balance constraints:
  - You can't just walk up walls; they only work on iron blocks / ship materials.
  - You have to jump to reach the next block, which requires you to lift off the ground. On Earth, trying to do this would instantly make you fall, so they only work in zero gravity.

# Flight Director

Takes as input, a sextant for a target.

* If we want temporary means, we still have to re-bind the sextant after flight, Or we could use a flight plan, bound to a sextant?

It controls a kinetic solver to get us towards the destination while avoiding obstacles, drift and other things.

1. Flies us up  
2. Travels us to a target destination while avoiding obstacles  
3. When we get close to the target, turn on a redstone pulse to signal whatever landing circuits we need to begin.  
   * We have an auto lander block which makes it easier for the player to safely land the ship on the planet. Or The player can build their own landing means easily using components provided to do so. 

# Components provided to allow players to build their own navigation/landing systems

* Sextant seeker  
  * Like a lodestone tracker but in 3d.  
* ~~Lidar~~ Radar used for distance detection  
  * Determine large distances  
  * If we cant easily repurpose transmitters for distance detection, we will just use lidar.  
* A block that sets the target orientation of a kinetic solver.  
* We already have a block that sets the target position of a kinetic solver (the flight director)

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

# Astronomy table

* Chart Orbit graph  
* Extra resources (Paper, books, or ink)  
* \= Solved Orbital Chart

# Interplanetary navigator (flight computer)

* Space Almanac  
* \[Origin Latest Graph Chart\] \+   
* \[Destination Latest Graph Chart\] \+  
* \+ time and energy  
* \= Flight Plan (displaying live inter-body distance, window efficiency, and fuel/time multiplier before hitting GO).

# Radar

* We have 2 variants. One for receiving and one for sending. We switch between them with a wrench.  
* We select a 2 item frequency for the item  
* It can emit redstone data if powered by redstone or vector data if supplied by vector information.  
* Receiving transceivers get the signal.  
* Any signal sent will return back to us if pointed at a planetary body   
* We need to do our own math to calculate the time we recorded that data.  
* We can use dishes to reflect and focus the signals towards a specific point or use antenna to broadcast the signal in all directions.

# Gathering orbital trajectory of planet

## Using / calibrating the telescope

1. Make a telescope  
2. Make a sextant  
   1. Obtain the Sidereal Anchor in the sextant  
      1. To calibrate, enter view of the sextant, and locate 3 or more fixed planetary bodies (stars or the sun)  
3. Find angles of planetary bodies using the sextant  
   1. Use the telescope while holding our sextant to see the coordinates relative to our sextants anchor.  
   2. It must be consistent between readings, If we have no sextant, the telescope cannot show any angular coordinates.

## Obtain earth orbital trajectory first (same as how we get planet data, but we point it at the sun instead)

4. Point a **solar-filtered telescope** (using tinted/framed glass) at the **Sun** and track background star shifts across days to solve your own planet's orbit around the Sun.  
   1. We calculate the reference frame of background stars and then calculate the coordinates of the sun.  
5. Observe the current time using a clock  
6. Use a graph writer and a graph sheet, use links to write this data to the graph chart  
7. Measure at different times for multiple data points   
8. Feet graph chart into an astronomy table to make the orbital trajectory

## Gather orbital trajectory of target planet

9. Observe the planet’s angle using a telescope  
10. Observe the current time using a clock  
11. Use a graph writer and a graph sheet, use links to write this data to the graph chart  
12. Measure at different times for multiple data points   
13. Feet graph chart into an astronomy table to make the orbital trajectory

## 

# Almanac

Allow multiple **Orbital Charts** (Earth/Home, Sun, target planets, and telescope-only moons) to be bound into an almanac.


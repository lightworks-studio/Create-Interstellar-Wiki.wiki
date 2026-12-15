
## Design Goals

- Space navigation requires precision, which makes fully manual flight difficult.
- Building an autopilot from scratch (even with sextant seekers or other blocks) would be too difficult for many players.
- As long as the navigator covers all possible use cases and all possible ships, we should use it; it would frustrate players if reaching other planets is too difficult.

## Sextant

Used to identify a celestial body's angle relative to you (what direction is it?). It can also be used to identify our location in space given a space almanac (a table of orbital data from celestial bodies), and if given your own location, to find the location of the body in space relative to us.

- Find the direction of this body to us.
- Find our location.
- Find this body's location.

A sextant measures the celestial body's angle relative to you (its altitude above the horizon), and from that single number — combined with the exact time and the body's known position from the almanac — you solve for your own position. In practice (Apollo ICAS) the same geometry was used to sight Earth's limb against the star field to determine spacecraft position. A single sight pins down a direction; with a baseline or known size, you get full position.

### Sextant Item Behavior

- You can look into it.
- We have the ability to select one or more planetary bodies.
- You can only select planets if they are in an almanac (in inventory).
- If the planet is too far to see with an almanac, we should be able to look at it through a telescope and use the almanac to find it again.
- Once it is calibrated, calibration abilities are gone.
- Bind it to an interplanetary navigator, telescope, OR vector link.
- A telescope's UI coordinates are offset from the sextant used, but outputted coordinates are objectified to literal position, invariant of sextant reference.
- When a bound block outputs a 3D vector (X, Y, Z), the sextant's target matches it.
- When a bound block outputs a 2D vector (X, Y), the sextant matches it based on direction in the night sky.
- Once a sextant is bound, the only way to unbind it is via a grindstone.
- We can peer into a sextant like a spyglass and it will show us where the target is pointed (arrow).
- We can specify as many bodies as we want, but we need at least 3 static bodies for an accurate reading of a telescope.

### Sextant as Analog Compass / Lodestone Tracker

- If we have an orbital chart or almanac, we can combine it with a sextant into a lodestone-tracker analog that identifies the location of another planetary body in space relative to us (as vector data).
- Sextant item can be bound to a lodestone or a planetary body given an orbital chart.

## Sextant Tracker / Finder

### Lodestone Sextant Orientation Tracker

- Put a sextant in here.
- It gives impulses for the direction of the target.
- An impulse in front tells us how close we are to the target (precisely).

### Sextant Finder

- A redstone block that emits signal in the direction of the sextant.

### Sextant Tracker (Block)

- Input: a sextant.
- Outputs: 4 redstone pulses + 1 in front/back.
- Can be used to tell a radar which way to point to gather distance data (takes a sextant bound to an orbital body via an orbital trajectory).

## Replacing / Integrating Interplanetary Navigation

- Attach the kinetic solver to the sextant tracker instead of the interplanetary navigator.
- The target is specified by the navigator; the sextant tracker decides how we reach that target.
- You can put a sextant in a kinetic solver to resolve the target position and orientation.

### Lodestone Sextant Position Tracker

- Provides position alterations to get closer to a target.
- Functionally similar to an interplanetary navigator.
- The auto-lander can be its own block (provide control to the solver in terms of position only), but we may keep this applied to the navigator.

### Interplanetary Navigation

- The interplanetary navigator can change the target of a sextant item to safely arrive at target coordinates (bind the sextant to the navigator).
- The sextant tracker orients the ship, not the navigator.
- For forward movement, attach the kinetic solver's directional impulses to the interplanetary navigator.

## Flight Computer and Flight Plan Calculator

Two options under consideration: two separate blocks, or one block that can be swapped with a wrench. A computer dedicated only to flight seems too single-purpose.

### Flight Plan Calculator

- Requires: almanac.
- Inputs: 2 graph charts.
- Generates one flight plan out the back.

### Flight Computer

- You can chain multiple together by placing them next to each other or by linking them via vector links or electrical cables.
- Requires: an almanac.
- Input: 1 flight plan.
- Runs through it to move the spacecraft to the destination planet.

### Interplanetary Navigator (Flight Computer) Inputs

- Space almanac.
- [Origin latest graph chart] + [Destination latest graph chart] + time and energy.
- Produces a flight plan (displaying live inter-body distance, window efficiency, and fuel/time multiplier before hitting GO).

### Flight Plan

- The plan has a time window; it expires (we obviously have to see the planet to fly to it).
- The flight plan becomes used when we land (it has usage percentage too).
- We need to generate the trip back separately.

## Making Interplanetary Navigation Work for All Situations

### Flying to a Planet

- Requires flight plan.

### Flying to a Landmark / Lodestone

- Must be in the same dimension.
- Requires a bound sextant.
- When we approach the target destination, switch to a landing position.
- Swap between the two by ejecting the current flight object and entering a new one.

### Manual vs Automatic Control

- **Manual:** Use a kinetic solver and a way to see what the target direction should be. Manually engage thrust. Use some magic to hold the ship in place to prevent slipping.
- **Automatic:** Use a kinetic solver to aim and the interplanetary navigator finds the target. We see a HUD element displaying the coordinates of the target. Start/stop/go.

## Kinetic Solver

- If we ever introduce inverse kinematics (legs), put that in a dedicated leg controller separate from the movement solver.
- Specify forces in a list.
- Add sculk force relay which takes a force type and directly attaches to a force object like a thruster or flywheel.
- Right-click controls or hub: place it down, name it.
- The sculk force relay could be used for legs in inverse kinematics (would need a new controller or movement computer).

### Force Concepts

- **Position:** Where the force is applied relative to the ship's current center of mass (CoM). That offset determines whether it creates rotational torque (lever arm) in addition to linear push.
- **Direction / Orientation:** Which way a directional thruster or propeller pushes (its thrust axis), or which axis a pure torque source (like a flywheel or gimbal) acts around.

### What You Need per Force Source

- **Linear / directional thrusters & propellers:** Position relative to CoM + thrust direction vector + max force (plus gimbal limits if vectoring).
- **Angular / torque sources (e.g., flywheels):** Rotation axis + max torque (and remember flywheel behavior: ship rotation opposes wheel spin unless compensated).

### Autopilot / Obstacle Handling (Concept)

- Sextant seeker for direction.
- A radar or lidar to detect obstacles.
- A way to easily use orbiting abilities to move around a planet.
- A system that engages forward thrust around obstacles by orbiting them.
- Keep turning until we have a clear path ahead, then go forward.
- Altitude sensor that determines when we need to switch to landing position.
- We can put an attitude sensor or something onto the sextant seeker for target orientation.

## Ship Navigator

- Requires a power source.
- The interplanetary nav only needs a trajectory plan inputted.
- Input via hopper/chute.
- Output the same way.
- Multiple can be chained together for increased computing capacity (allowing for larger distances).

## Radar

Radar blocks have a few purposes:

- Sending redstone / vector information over MUCH farther distances.
- Radio transmission.
- Detecting distances of planetary bodies.

### Radar Emitter/Receiver

- Requires electrical power.
- Must be pointed towards or near a dish in order to work.
- The radar emits data sequentially, and can relay a redstone pulse or vector data transmission.
- Use vector links (or vector data) to transmit or receive data for detailed data transmission.
- We can transmit visual data from observatory light sensors as well.
- Two variants: one for receiving and one for sending. Switch between them with a wrench.
- Select a 2-item frequency for the item.
- It can emit redstone data if powered by redstone, or vector data if supplied by vector information.
- Receiving transceivers get the signal.
- Any signal sent will return back to us if pointed at a planetary body.
- We need to do our own math to calculate the time we recorded that data.
- We can use dishes to reflect and focus signals towards a specific point, or use an antenna to broadcast the signal in all directions.

### Radar Dish

- The more dish blocks you use, the further the range.

### Aiming a Radar Towards a Planetary Body

- Use a sextant tracker (takes a sextant bound to an orbital body via an orbital trajectory) to tell the radar which way to point to gather distance data.

## Telescope

- Allows you to calculate the X and Y axes of objects in the sky.
- Stays put when you stop looking through it.
- Requires a sextant to get precise coordinates from.
- Right-click the telescope with the sextant in hand to open it with coordinates. If not holding a sextant in offhand or right hand, coordinates will not show, and vector coordinate readings will be 0,0.

## Observatory / Telescope Content

How do we keep the observatory useful even after gathering planetary data?

- One purpose is to keep trajectory paths up to date by recording orbital data autonomously. Some aspects of getting trajectory paths still require observation even after we have the planet's orbital trajectory.

### Light Sensor Blocks

- Can be used for observatories and telescopes, or for surveillance.
- Use glass pane to zoom in (Create framed glass acts as a lens).

### Scope Viewer (WIP)

- You can attach a graph writer to it with a book. When clicking a planet, it displays coordinate data and writes it to the graph writer if attached.
- Essentially a telescope without the lens part; we have ways to move the camera, zoom in, etc.

## Gathering Flight Trajectory

### To Gather Orbital Trajectory

- Observe the planet's angle using a telescope (what angle is the planet relative to us).
- Observe the planet's distance using a radar, with the angle information provided by the telescope.
- Mechanical servo moves towards a given angle.
- Observe the current time using a clock.
- Use a graph writer and a graph sheet; use links to write this data to the graph chart.
- Measure at different times for multiple data points.
- Feed graph chart into a star table to make the orbital trajectory.

### Using / Calibrating the Telescope

1. Make a telescope.
2. Make a sextant.
3. Obtain the Sidereal Anchor in the sextant.
4. To calibrate, enter view of the sextant and locate 3 or more fixed planetary bodies (stars or the sun).
5. Find angles of planetary bodies using the sextant.
6. Use the telescope while holding our sextant to see the coordinates relative to our sextant's anchor.
7. It must be consistent between readings. If we have no sextant, the telescope cannot show any angular coordinates.
8. Obtain Earth orbital trajectory first (same as how we get planet data, but point at the sun instead).
9. Point a solar-filtered telescope (using tinted/framed glass) at the Sun and track background star shifts across days to solve your own planet's orbit around the Sun.
10. Calculate the reference frame of background stars and then calculate the coordinates of the sun.
11. Observe the current time using a clock.
12. Use a graph writer and a graph sheet; use links to write this data to the graph chart.
13. Measure at different times for multiple data points.
14. Feed graph chart into an astronomy table to make the orbital trajectory.

### Gather Orbital Trajectory of Target Planet

- Observe the planet's angle using a telescope.
- Observe the current time using a clock.
- Use a graph writer and a graph sheet; use links to write this data to the graph chart.
- Measure at different times for multiple data points.
- Feed graph chart into an astronomy table to make the orbital trajectory.

### To Obtain Flight Plan

- Gather orbital trajectory of Earth.
- Gather orbital trajectory of the destination planet.
- We can only see moons on a telescope.
- When we have our orbital trajectories, bring them together into a trip planning computer.
- Put them together with some other resources.
- (Early game: either the trip planner can't plan a trip that isn't within a specific range, or we need more interplanetary navigators.)
- We can display the orbital trajectories on a large painting or display link.
- Timing matters. Launching off-window isn't necessarily impossible; it can just cost extra fuel/delta-v or take longer.

### Make an Almanac

- Allow multiple orbital charts (Earth/home, Sun, target planets, and telescope-only moons) to be bound into an almanac.

### Automating Orbital Readings

- Use a sextant tracker (takes a sextant bound to an orbital body via an orbital trajectory).
- It tells the radar which way to point to gather distance data.

## Graph Charts / Astronomy Table

### Graph Writer

- The graph writer takes a list of 6 columns and enters it in a timeseries.
- When given a pre-written graph, the table headers are fixed.

### Graph Charts

- We can make a standard graph chart.
- We need a special graph chart that has its column headers preset.
- It automatically sets its name to the target planet being observed. If we point it at the sun, the target planet becomes the planet we are currently on.

### Astronomy Table

- We make use of an orbital graph that has preset columns. If we use a regular graph, our astronomy table must simply guess what each column is for.
- 2 item inputs, 2 item outputs.
- We get an orbital chart.
- We take an orbital chart and combine it with another graph chart containing up-to-date information to get a flight plan.
- The table requires resources (computing time, items, or something else).

**Chart orbit graph recipe:**

- Orbital graph chart + extra resources (paper, books, or ink) = Solved orbital chart.

**Flight plan / navigation data:**

- A single data point of the target planet (same data as orbital information, plus distance information from the radar) can be used in the astronomy table flow.

## Open Implementation Tasks (Navigation)

- Finish sextant calibration functionality.
- Finish sextant telescope behavior.
- Finish new astronomy table function.
- Make a way to combine orbital charts into an almanac.
- Use an almanac to direct a sextant.
- Make a sextant finder.
- Make radar dish functionality.

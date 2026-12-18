We want to increase the challenge, as well as the customization players can have in terms of thrusts 

Our thrust assembly is similar to steam engines in that we have certain requirements to generate thrust for all thrusters:
1. combustion engine size
2. nozzle size
3. fuel supply
4. oxygen supply

## Thruster blocks
### Combustion chamber 
  * We input fuel and oxygen into the top and or sides  
  * Multi-block (It can be 1x1, 2x2 or 3x3, just like fuel tanks, but we can tilt it on its side too)
  * The rocket's reaction is dependent on redstone. Redstone on = thrust; Redstone off = no thrust.  
 
### nozzles
* The nozzle must be connected directly to the combustion chamber or afterburner
* All nozzles are Multi-block

#### Wide-cone nozzle
* Used primarily for rocket engines.

#### Narrow cone nozzle
* Used primarily for jet engines

### ~~Afterburner~~
Skip for now, lets keep things simple.

### Liquid hose
* Acts as an easy way to transfer fuel between simulated contraptions without having to store them as tanks and use docking connectors.

## Building a rocket thruster
Our rocket thruster requires the following
- Oxygen and fuel tank
- Mechanical Pipes (injectors if you will) to feed the oxygen/fuel directly into the combustion chamber
- A nozzle comes after the combustion chamber and it's how we get thrust.

Power the combustion chamber with red-stone. If we have enough fuel/oxygen and each component is big enough relative to one another, we can produce thrust.

## Building a jet thruster
Pretty much the same, but with the following changes:
- Instead of an oxygen tank, we use the atmospheric concentrater to convert atmospheric air into oxygen.
  - The atmospheric concentrater already exists in-game, It produces oxygen and pumps it too (no mechanical pump required)
- We use a fan to make the oxygen concentrater get air faster, increasing oxygen production.

## RCS Thrusters
An RCS thruster is just a thruster that can tilt a rocket ship. We don't have to add anything new here, we simply put thrusters in different positions on the rocket and use them to tilt the rocket one way or another.

## Gimbal Thrusters
Same situation, We dont add anything new to create gimballed thrusters, we simply attatch the entire thruster setup to a tilting mechanism, so we can tilt the entire thruster from the outside. We could however add the following new components to make this easier:
- Hydraulic rods (Like something similar to https://modrinth.com/mod/create-aeronautics-transmission-linkage)

-------


-------


-------

## IRL Thruster components:
### What is shared between all thrusters?
* Combustion chamber 
  * It's self-sustaining once started  
  * The nozzle must be connected directly to the combustion chamber or afterburner   
* **fuel injector** (delivers fuel into the combustion section), **fuel pump, nozzle** (Supplies fuel from the tank)
  * For this, we just use create's mechanical pumps and pipe system instead of adding our own block.
* **ignition** (starts combustion)   
  * This is just a Redstone pulse, applied to the combustion chamber

### Rocket engine
* **Oxidizer injector, oxidizer pump**  
  * Just use create components  
*  **rocket nozzle extension**

## To turn a regular thruster into a gimballed thruster:
* **Gimbal Mount – Replaces the standard fixed engine mount and allows the thruster to pivot.**  
* the nozzle does NOT connect directly to the stationary vehicle frame. It is attached to the combustion chamber, and both move together.  
* The entire engine assembly pivots as one unit:  
  * Injector  
  * Combustion chamber  
  * Nozzle connector  
  * Nozzle and bell  
* **Gimbal Actuators – Attach to the mount and physically move the thruster.**

### Jet engine

* **Air intake (create fans)**  
  * Create fan or titanium fan  
* **Air compressor (convert air into oxygen gas)**  
  * We can repurpose create oxygen feeder for this purpose  
    * We don’t need a mechanical pump to pump fuel into the combustion chamber because this block already does that.  
  * **turbine**   
    * After combustion. Extracts energy from exhaust to power the compressor.  
    *   
* **afterburner ~~(optional)~~**  
  * The afterburner comes after the combustion chamber and before the nozzle, you stick more fuel into it and use redstone pulse for a temporary increase in thrust 

### Nozzle differences 
* A rocket has a wide (outward cone)  
* A jet has a tapered (inward cone)

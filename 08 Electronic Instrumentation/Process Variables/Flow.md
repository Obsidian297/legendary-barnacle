# Basics of Fluids

Flow is defined as the amount of volume of liquid flowing thru a given area at a given moment

$$Flow = Velocity \times Area$$

To understand how flow is measured, it's important to understand the types of flow

- Laminar
Here, the particles are travelling parallelly to the flow of the liquid

- Turbulent
Here, there is a transverse component to the particles' velocity in the liquid flow


$$ R = \frac{Dv\rho}{\mu}$$

Where

- $R$ is the Reynold's number
- $D$ is the diameter of the throat of the installation
- $v$ is the velocity
- $\rho$ is the density of the fluid
- $\mu$ is the viscosity of the fluid

If the Reynold's Number is less than 2000, then it is laminar flow

If the Reynold's Number is more than 4000, then is it turbulent flow

2 systems are said to be dynamically similar if they have the same Reynold's Number regardless of the geometry

## Energies of a Fluid

- Potential Energy

$$PE = \rho g h$$
This is du to the position/height of the liquid above some fixed level

- Kinetic Energy

$$KE = \frac{1}{2}\rho v^{2}$$
This is du to the velocity of the liquid

- Pressure Energy

$$Press.E = \rho V$$

- Internal Energy

This is du to the friction of fluid over one another, which causes an increase in [[Temperature]]

The sum of these energies will remain constant

## Viscosity

Viscosity is fluid friction. It is experienced in 3 ways

- Fluids in contact with channel walls are at rest while those at the centre move at max velocity, assuming laminar flow
- Layers of fluid at the centre move at max velocity, which gets slowed by the slower layers. This max velocity is called $\textbf{mean velocity}$
- Slower layers get sped up by faster fluids

There are 2 types of viscosity

- Dynamic viscosity

$$\mu_{d}=\frac{F}{Av}$$

- Kinematic velocity

It is the ratio of dynamic viscosity of a fluid to its density at the same temperature

$$\mu_{k}=\frac{\text{dynamic viscosity at T}\degree}{\text{density at T}\degree}$$

## Bernoulli's Theorem

Assuming

- Closed pipe (so velocity at edges is 0)
- Laminar flow
- steady flow

Bernoulli's Theorem states that the sum of potential, kinetic and pressure energy is **constant** along any streamline

# Orifice Plate

It is a differential pressure flowmeter. It creates a permanent loss in pressure

Here, an annular ring is put in the closed pipe, causing the fluid flowing to become faster right after the orifice. Du to Bernoulli's Theorem, as the fluid right after the orifice is faster, it has lesser pressure. Now, using a differential Pressure measure, we can find out the flow rate

To reduce the turbulence, we can elongate the nozzle

Drain hole is added below the orifice, which counters the buildup of material

Vent hole is added above the orifice, which counters air pockets there. 

#elab 
Air pockets cause issues as they represent an area of low pressure, which causes an error in the actual pressure in the liquid

$$Q = CA_{2}E\sqrt{\frac{2g \Delta p}{\rho}}$$

Where

- Q is the flow
- $C=\frac{\text{actual volume flowing}}{\text{theoretical volume flowing}}$
- $A_{2}$ is the area of the orifice
- E is the correction factor
- $\Delta p$ is the difference in pressure

There are 2 alt types 

- Segmental orifice 

This is used is when there's appreciable buildup of undissolved matter in the fluid, like cement or petrochemicals. Here, there's a wider aperture to let the undissolved solids pass.

- Eccentric Orifice

This is used when the fluid has undissolved frozen/solidified components, like for solid ice or when there's a lot of bubbles. The bubbles get pushed down and released by the larger hole.

The cons of the orifice plate are

- Square root law, regarding the differential pressure
- Invasive
- The installation has to be perpendicular to the flow

# Venturi Tube

Here, the solid content of the liquid is far too high for the orifice type. So, we lengthen the throat.

The pressure loss is regained as we widen the pipe slowly

| Pros                                                                        | Cons                                                           |
| --------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Simple operation                                                            | Expensive                                                      |
| Low head loss as the pressure loss is decreased as we widen the pipe slowly | Installation is very critical, it must be perfectly horizantal |
| No moving parts                                                             |                                                                |
| Higher solid content tolerance, like pulp                                   |                                                                |

# Rotameter

This measures the vertical flow of fluid.

Even tho it is called a float, it is identical to [[Level#Displacer|displacer]] in operation. It is made of either metal or glass. 

It has a tapered shape

The resolution is very poor, but this is very easy to produce.

This is preferred with clear liquids or when the undissolved solids are much smaller than the gap
![[Pasted image 20250219164359.png]]
# Electromagnetic Flowmeter

It uses [[Motional EMF#Faraday's Law|Faraday's Law]] 

It only works if the liquid is conductive.

$$E \propto BLV$$

Where

- $L$ is the distance between the two electrodes
- $V$ is the flow of the liquid




A [[Magnetostatics#Magnetic Field|magnetic field]] is applied perpendicular to the flow inside an electrically insulated pipe, which allows us to measure the potential difference between 2 electrodes.

Talking about the excitation of the field coil

- Pure DC isn't recommended du to the [[Polarization]], which will mess up the potential difference
- Hence, [[AC]] is preferred. However, just running sinusoidal means the following issues arise
	- [[Transformer]] effect
	- High power consumption
	- Zero [[Instrumentation#Drift|Drift]] occurs over time, due to the outside signals undergoing the transformer effect
- Using non sinusoidal excitation at a lower frequency, which gives the following advantage
	- Reduced power consumption
	- Better penetration
	- Automatic zero adjustment as the transformer effect is neglected as this is a different frequency from the other signals 

# [[Ultrasound]] Flow-meters

Ultrasonic flowmeters measure the velocity of a flowing medium by monitoring the interaction between the flow stream and an ultrasonic sound wave transmitted through/into it

## Doppler Flow Meters

These flow meters use the Doppler Effect

$$F' = F( 1\pm \frac{2V}{C} cos\theta)$$

| Pros                                                              | Cons                                       |
| ----------------------------------------------------------------- | ------------------------------------------ |
| Most suitable as a flow indicator (ie, accuracy isn't a priority) | Flow must contain discontinuities          |
| Cheap                                                             | Cannot monitor clear liquids               |
|                                                                   | Pipeline must be acoustically transmittive |
## Transmissive Flow Meter

This measures the flow by sending 2 pulses, one upstream and another downstream

$$\Delta T = \frac{2D\bar{V}}{C^{2}- V^{2}}$$
#caveat 
- $\bar{V} = Vcos\theta$
	- Due to this angle dependence, this is one such instrument where the angle of installation determines our resolution 
- Distance should be taken between the two transmitters, not the diameter of the pipe
- This is used when the liquid doesn't have much dissolved impurities
- For highly viscous liquids, we prefer to not use this, since the $c$ will become comparable to the velocity of the liquid 
# Vortex Flow Meter

This works on the principle that is a bluff (a non streamlined body) is placed in the flow stream, vortices will be shed from the body, and that the rate of shedding is directly proportional to the flow velocity

A bluff body has non streamlined and is symmetrical, capable of generating vortices of a wide range of Reynold's Numbers

The ratio of the body width to pipe diameter > 0.2

Now that the bluff has been selected, we must detect the vortices, using one of the following

- Ultrasound
- Thermal
- Strain


| Pros                                                                                                                                                | Cons                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Handles a wide range of fluids, gases can lie between $2\times 10^{3}$ and $10^{5}$, fluids can lie between $4\times 10^{3}$ and $1.4\times 10^{5}$ | Critical Installation, Must be placed 20 dia of straight pipe upstream and 5 dia of straight pipe downstream |
| Output of the meter is independent of the density, Pressure and [[Temperature]]                                                                     | No protrusion in the flow                                                                                    |
|                                                                                                                                                     | Uniform velocity profile                                                                                     |
|                                                                                                                                                     |                                                                                                              |


# Mass Flow Meters

The advantage of a mass flow meter is that pressure, temperature and density are no longer consideration.

The main interfering parameter is 2-phase flow, ie, 2 of gas/liquid/solid are flowing together in the same pipe

There are 2 types 
- Inferential
- True

## Coriolis Mass Flowmeter

This is an inferential mass flow meter

Here, we have a sensor and a signal processing transmitter. The flow tubes vibrate at their natural frequency. 

Due to the inertia of the flow, if the tube moves up, the fluid pushes down to resist being moved upwards. This causes twisting due to the Coriolis Effect

Sensors measure the amount of bending. This causes a phase shift in the signal, which is proportional to the flow rate

Lower the frequency, higher the density

Higher the phase shift, higher the flow rate

Regarding undissolved substances, the Coriolis Flow Meter doesn't care about the purity of the flow, the two substances can even move in opposite directions, the Coriolis Flow Meter will relay the flow regardless.
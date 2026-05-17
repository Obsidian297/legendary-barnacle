There are 4 ways to measure level electromechanically
- Float
- Displacer
- Rotating Elements
- Electromechanical Level

# Float
Level detection of liquids is often done with a float type level switch (**called a Reed switch**)

The float moves on a mechanical arm or sliding pole and activates a switch when the level moves it upward. Some floats can have a small magnet.

These are often used in open tanks.

The simplest form of a float system for level measurement consists of a float, a small cable, two pulleys and a suspended weight outside the tank.


| Advantages                             | Disadvantages                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Very simple and repeatable             | It has a lot of mechanical considerations, which makes it not very repeatable over its lifetime |
| Good for on/off or binary requirements | It only works in open tanks                                                                     |
| Doesn't displace liquid                |                                                                                                 |

# Displacer

For these sensors, following parameters are important

- relative density
- weight of sensor
- volume of sensor
- level of medium

This is best for liquids and continuous measurement, preferably in an open tank

| Advantages               | Disadvantages                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------------- |
| Very simple and accurate | It has a lot of mechanical considerations, which makes it not very repeatable over its lifetime |
|                          | It cannot work when relative density changes                                                    |

#caveat 
As this is dependent on the relative density, the calculations also involve the [[Temperature]]




# Electromechanical Level Measurement

## Pulley

Here, we will use a force [[Instrumentation#Transducer|Transducer]], which provides a 4-20mA output. 

It is a pulley system.

To avoid ripples when we add the fluid, we can put the sensor in a bypass pipe, which is protected from these ripples.

Sometimes, a bypass pipe isn't available, so we can use a stilling rod, which protects the sensor.

This can be used to measure the height of seperation between two products


| Pros                                                         | Cons                                                                                            |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Can work in open and closed tanks                            | It has a lot of mechanical considerations, which makes it not very repeatable over its lifetime |
| Simple to use                                                |                                                                                                 |
| Provides continuous measurement                              |                                                                                                 |
| Can find the height of separation layer between two products |                                                                                                 |

## Rotating Paddle

It detects the [[Rotational Quantities|change in inertia]]. It rotates constantly and stops once the process variable reaches a particular level.

It is mounted off to the side of the paddle so that it avoids the flow stream


| Pros                      | Cons                                         |     |
| ------------------------- | -------------------------------------------- | --- |
| Used for sticky solids😏  | Cannot be used for liquids or light products |     |
| It gives spot measurement | Very specific to the nature of susbtance     |     |

## Plumb Bob

It is a weight that lowers by a motor until it lands on the surface of the material.


| Pros                                                                 | Cons                                                                              |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Independent of density, moisture and granular size                   | The medium needs to be able to provde sufficient resistance to stop the plumb bob |
| Can be used for both solids and liquids                              |                                                                                   |
| Counter remains set to the last measured height until initialisation |                                                                                   |

# Using conductivity

This is only helpful for liquids that behave as [[Conductor]]

This measures by checking when the current is able to complete the circuit

| Pros                                                                               | Cons                                                          |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Provides spot measurement                                                          | The liquid cannot be greasy                                   |
| Very simple                                                                        | It cannot work when the conductivity changes with temperature |
| Due to thresholding, it can overcome ripples                                       | [[Polarization]] effects can occur                            |
| It can easily be used with [[Controller]], tho multiple electrodes need to be used |                                                               |

#elab 
Why can't DC be used?

 - We want a zero for ease of biasing
 - Polarisation effects are minimised

Hence, we use [[AC]]

This is akin to [[MOSFET|MOSCAP]] measurements

An [[Induction|inductive]] sensor can also be used, which avoids polarization. This works on the process of [[Motional EMF#Faraday's Law|Faraday's Law]]. It is wider, but has more applications.

All of the above are contact types, ie, there are situations where they aren't applicable, like for potable control variables.

# Vibrating Fork

These work on the basis of [[Piezoelectric Effect]].

These consists of

- vibration fork


| Pros                                                                                                  | Cons |
| ----------------------------------------------------------------------------------------------------- | ---- |
| It can shift its resonance frequency to adjust for its forks getting coated with the process variable |      |
| Spot measurement                                                                                      |      |
| Can be put in any orientation                                                                         |      |
| No mechanical moving part                                                                             |      |

Even solids can be measured

# Ultrasonic Gap

Using ultrasound, liquid fills in a gap. Using the piezoelectric effect, it can be used as an ON/OFF.


| Pros                                                      | Cons                                                                                          |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Spot type                                                 | Only for liquids                                                                              |
| Very wide range of Pressure and [[Temperature]] operation | Contact type                                                                                  |
| No maintenance                                            | If the liquid being measured has suspended particles, they need to be of a very specific size |

# Using Pressure Transmitter

It uses Pascal's Law

| Pros                            | Cons                                                    |
| ------------------------------- | ------------------------------------------------------- |
| Provides continuous measurement | Contact type                                            |
|                                 | Specific Gravity plays a role ([[Temperature]] fuckery) |

In open tanks, the pressure on the surface of the liquids = $P_{atm}$

If the pressure on the surface isn't $P_{atm}$, use a differential sensor, akin to [[Feedback#Comparator|comparator]] (measuring the pressure at the top and the bottom, and taking the difference).

Most sensors will compensate for the extra pressure

Sensors can be placed above the tank, which can help in the longevity of the sensors

# Level Measurement of Solids

Ultrasonic level measurement tech is based on the fact that the sound travels through a medium with a known propagation speed.

Here, we use the Pulse Time of Flight

| Pros                   | Cons                                            |
| ---------------------- | ----------------------------------------------- |
| Continuous Measurement | They need to located far away from obstructions |
| No contact             |                                                 |
| Very accurate          |                                                 |

Here, we employ the use of [[Instrumentation#Hysteresis|Hysteresis]] to not read splashes of the liquid.

## Echo Suppression

This refers to positioning and angling the senor so that the sensor doesn't receive any echoes, we set up a threshold curve

Hence, any reflections that are larger than the threshold echo are the ones we care about.

Here, we use [[Fourier Analysis]] to look at the system

# Using [[Capacitance]]

Using the formula $$C = \frac{A\epsilon}{d}$$
When the process material replaces the empty space or air in the vessel, the capacitance of the capacitor increases

It is continuous level measurement, mostly suitable for liquids

It is useful for level limit detection.

However, it is not recommended for solids(hydroscopic), as they tend to absorb moisture, which will change the $\epsilon$ value

The system consists of a the tank wall and probe

However, it is invasive way of measuring, similar to the conductive sensor.

Capacitive type can sense liquid-liquid interface, but only if it is dipped considerably
# Using microwave transmitter

A microwave level transmitter, sometimes called a radar level gauge, uses a RADAR (Pulse Time of Flight) measurement method or frequency modulated continuous [[EMWave]]

You can use a horn for a wider area of coverage or a precise tube to guide the wave.

An issu with PTOF is [[Aliasing]], where an object hides behind another. 

PTOF is good for distance, CW is good for speed.

This is because CW has no time mark since it's continuous, ie, there's no way to differentiate.

Hence, we use FMCW, which changes the frequency at a given time period, allowing it measure both distance and speed, as the [[Echo]] gives us both $\Delta f, \Delta t$

The principle of operation of FMCW is

![[WhatsApp Image 2025-01-29 at 15.59.33_3df8c273.jpg]]

It provides level, spot and continuous measurements.

There is no concern of RADAR causing damage since it's very low power. It's also independent of temperature, pressure or dust.

However, be careful of the following

- transmitter axis must be perpendicular
- front edge of the antenna horn must be placed towards the liquid
- avoid central position of the tank
- avoid measuring into the vortex
- froth formation, tho a guided rod could be used here

It's also very expensive

## Continuous Level Measurement

$$v = \frac{c}{\sqrt{\epsilon_{r}}}$$

$$\epsilon_{r}= 1 + (\epsilon_{ref} - 1)\frac{PT_{ref}}{P_{ref}T}$$

Where

- $\epsilon_{r}$ is the relative permittivity of a gas at a given pressure and temperature
- $\epsilon_{ref}$ is the standard relative permittivity of the gas
- $P,T$ are the current pressure and temperature
- $P_{ref}, T_{ref}$ are the standard pressure and temperature

Similar to [[Ultrasound]]

$$R = \frac{(\sqrt{\epsilon_{r_{2}}}-\sqrt{\epsilon_{r_{1}}})^{2}}{(\sqrt{\epsilon_{r_{2}}}+\sqrt{\epsilon_{r_{1}}})^{2}}$$

#caveat 
When calculating the echo time, remember to account for the fact that the echo bounces and has to travel the same distance twice
## Why is measuring speed imp
#elab 

- For low level, speed is imp, for high level, overflow becomes imp
- it is useful when the process variable is flowing out 
 However, ma'am says it's largely a selling gimmick

# Laser


It is continuous measurement. 

It sends a pulse of light, and measures the time of the reflection

It works on the same principle as [[Level#Using Pressure Transmitter|ultrasonic level sensors]], however, lasers have higher resolution as it uses the speed of light. 

Following are the requirements

- The interface has to be reflective to light, so coal can't be measured with lasers
- There is a limit to the dust and smoke that the laser can tolerate before it starts to diffuse
- Needs to be placed perpendicular to the surface
- Very very costly

## Point with stirrers

Du to the high resolution, it can be placed near stirrers.

However, if the liquid is transparent, the laser can pierce the hole, so make sure the liquid is opaque.






These take a variable DC input and convert it into constant DC

|                                                         | Buck                                          | Boost                                     | Buck-Boost                                |
| ------------------------------------------------------- | --------------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| Circuit                                                 | ![[Pasted image 20251120020840.png\|200]]     | ![[Pasted image 20251120020914.png\|200]] | ![[Pasted image 20251120020935.png\|200]] |
| [[Control System#Transfer Function\|Transfer Function]] | D                                             | $\frac{1}{1-D}$                           | $\frac{-D}{1-D}$                          |
| Voltage Ripple                                          | $\frac{1}{8}\frac{D(V_{D}-V_{0})}{f_{s}^2LC}$ | $\frac{V_{0}D}{RCf_{s}}$                  | $\frac{V_{0}D}{RCf_{s}}$                  |
| Current Ripple                                          | $\frac{V_{D}D(1-D)}{2Lf_{s}}$                 | $\frac{V_{0}D(1-D)^2}{2Lf_{s}}$           | $\frac{V_{0}(1-D)^2}{2Lf_{s}}$            |

# Cuk Converter

This is a specialised version of a buck-boost converter
![[Pasted image 20251120021254.png]]
Here, the capacitor acts as a primary means of storing and transferring energy from the input to the output

It charges based on the current flowing through the inductors

The main advantage of this converter is the **continuous currents at the input and output of the converter**. 

The main disadvantage is the high current stress on the [[Switch]]

# Motor Drivers

This is an #application of the the DC-DC converters

Now, look at [[DC Motor]]. These have an [[Induction]], which causes back-EMF

When we put a motor driver here, the output voltage has two relations

- One is the transfer function of the DC-DC converter
- other is the nodal equation across the output node

## Two Quadrant Drive

![[Pasted image 20251120023610.png]]
Essentially what we have is a device that will act as a Buck converter during motor operation **(T1, D2)** , and as a boost converter during regeneration (here, the back emf acts as the source) **(T2, D1)**

## Four Quadrant Drive

![[Pasted image 20251120024222.png]]

Here, we have 4 modes of operation

1. Forward Motoring (Buck)
	1. Here is the state of the [[Electronic Device]]
		1. ON: T1, T2
		2. OFF: T2, D4
	2. Here, the motor is rotating in CW 
2. Forward Regeneration (Boost)
	1. Here is the state
		1. ON: T4, D2
		2. OFF: D1, D2,
	2. Here, the motor begins to stop. It now acts as a generator.
		1. $V_{a} = Eb - I_{a}R_{a}$
		2. $V_{D} = \frac{V_{a}}{1-D}$
3. Reverse Motoring (Buck)
	1. Here is the state:
		1. ON: T3, T4
		2. OFF: D2, T4
	2. Here, the motor is rotating in CCW
4. Reverse Regeneration (Boost)
	1. Here is the state
		1. ON: T2, D4
		2. OFF:  D3, D4

# Discontinuous DC-DC Converter

Discontinuous conduction means that at some point, the current hits 0

During that interval, the inductor's current is 0

$$\frac{V_{0}}{V_{d}} = \frac{D}{D+\Delta }$$

The current comes out to be $$I_{0}=4I_{LB}D \Delta = \frac{V_{d}D \Delta }{2Lf_{s}}$$

Eliminating $\Delta$, we get

$$\frac{V_{o}}{V_{d}} = \frac{D^2}{D^{2}+ \frac{1}{4}\left[ \frac{I_{0}}{I_{{LB}}} \right]}$$

![[Pasted image 20251120030418.png]]


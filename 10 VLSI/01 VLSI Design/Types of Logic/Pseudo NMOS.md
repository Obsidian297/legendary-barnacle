# Comparing CMOS with NMOS Tech

- PMOS are often double the size of NMOS, it's means you'll have to do 3 times the work. The load presented to every driver is 
- Using the power equation for capacitance $(CV^{2}f)$, we see the following
	- CMOS has 0 static power consumption, however, it has a much higher slope due to the higher capacitance
		- CMOS would like to reduce the slope so that the crossover frequency is much higher
	- NMOS has non-0 static power, but then it has a lower slope
		- NMOS would like to reduce the static power, so that the crossover frequency is much closer to 0

However, NMOS is used much less now due to the fact that if you put a current source, the NMOS would need be much larger to sink it.

However, there's motivation to learn about NMOS, specifically, pseudo-NMOS.

In pseudo NMOS, I can replace the pull up network with a PMOS with its gate grounded, and then putting a capacitor between the NMOS' source and drain. However, the output can never be 0, unless you make the NMOS infinite size
# Pseudo NMOS Design

![[Pasted image 20250909155911.png|800]]

Here is an [[Inverter]] made using Pseudo NMOS


$V_{o}=(V_{i}-V_{Tn})-\sqrt{(V_{i}-V_{Tn})^{2}-\frac{(VDD-V_{Tp})^{2}}{\beta}}$ 

Thus, $\beta$ must be large enough to make the term inside the radical always positive.

Thus, this tells us that the saturation current for the NMOS must be greater than that of the PMOS.

We will use the following terms
- $V_{i}' = V_{i}-V_{Tn}$
- $V_{2} = VDD - V_{Tp}$
- $V_{iH} = \frac{2V_{2}}{\sqrt{3\beta}}$
- $V_{oL} = \frac{V_{2}}{\sqrt{3\beta}}$
	- We want the output to be around the order of $V_{Tn}$, so that it can drive other [[Logic Gates]]
	- Equating the output to $V_{Tn}$, we get $\beta = \frac{1}{3}(\frac{VDD - V_{tp}}{V_{tn}})^2$
	- $\beta$ comes around 3-6


There needs to be a certain ratio between the [[MOSFET]] sizes, else we won't be able to drive the circuits, mainly, the NMOS needs to be larger.

This removes one of the downsides of NMOS, we cannot say that the [[Capacitance]] would be lower, since the NMOS itself needs to be larger

# Charging/Discharging

- The rise time is related to the PMOS' geometry
	- The equation doesn't care about the NMOS
	- The rise time is only dependent on the device specifications
- The fall time isn't that relevant, since the NMOS is already made larger to satisfy the static conditions
	- While handling discharge, we will assume that the NMOS will be sinking both the capacitor and the PMOS' saturation current
	- This gives us an overshoot, because the PMOS won't always be in SATURATION, it will go to LINEAR, decreasing the current

# Creating other Logic Gates

Once the basic pseudo nMOS inverter is designed, all the other logic gates can be derived, with the CMOS rules applying only for the NMOS

#elab 
This feels weird, especially after doing CMOS design
- We don't need to separately size the PMOS, we only care about it for the rise time
- We don't need multiple PMOS, just 1

This can be understood by the fact that we only care about PMOS when we are charging the output, at that point, we can ignore the NMOS channels

# Making it more efficient

Here, what we can do is that instead of grounding the PMOS all the time, we can have the PMOS only be ON when we need it to be. 

This is done by making the complimentary function on another circuit using NMOS. This will ensure that the PMOS will be only ON when needed

This is used in [[Sample and Hold Circuit]] since we need both TRUE and COMPLIMENTARY logic there

This is also similar to the [[OpAmp Design Considerations#Folded Differential Amplifier|Folded Cascode]]

![[Pasted image 20250920112435.png]]

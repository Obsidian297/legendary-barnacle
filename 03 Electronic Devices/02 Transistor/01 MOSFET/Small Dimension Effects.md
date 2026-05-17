# Velocity Saturation

This is very prominent in strong [[MOSCAP#Inversion|Inversion]]

![[Pasted image 20250701235401.png]]

Basically, after integrating, we have a factor of $\frac{1}{1+\frac{V_{S}}{LE_{Crit}}}$
## In case of very small length

![[Pasted image 20250702000003.png]]

# Charge sharing between gate, source and drain
## Short Channel
In case of a short channel, our $V_{T}$ changes.

We make the following assumptions
- In the threshold voltage expression, we change the body effect coefficient to be $\gamma \frac{\hat{Q_{B1}}}{Q_{B}}$
- That fact is derived from changing $\frac{Q'}{C'} \rightarrow\frac{Q}{C}$, ie, multiplying area

![[Pasted image 20250708203637.png]]

## Narrow Channel

In case of narrow channel, the [[Mechanics of Dielectrics#Fringing Fields|fringing fields]] start playing a role, which causes an increase in the [[Electrostatics#Electric Field|electric field]], causing quicker inversion.

![[Pasted image 20250708204801.png]]

![[Pasted image 20250708204736.png]]


## HALO Implants

To limit the extent of the depletion region, we can increase the doping concentration near the D,S

If the length is decreased, the HALO implants merge, which increases $\gamma$, which is not ideal.

# DIBL

Aka, drain induced barrier lowering.

Due to small size, the field present is not only due to the gate, but also D,S

![[Pasted image 20250708210710.png]]

Due to DIBL, at the same voltage, the shorter channel will have larger current, which basically means that the threshold has decreased

DIBL is why $I_{DS}$ increases in weak saturation

![[Pasted image 20250708210856.png]]

# Punchthrough

![[Pasted image 20250708211112.png]]

Here, the substrate is doped very ihtly, causing the depletion regions to extend a lot.

In fact, if punchthrough occurs, the device can't be turned off
# Current vs Gate Voltage

$$I_{D} = KV_{d}((V_{G}-V_{T})-\frac{1}{2}V_{d})$$

We expect a straight line approximation, but there are two non-linearities
- At lower $V_{G}$, the current exponentially decreases
- At higher $V_{G}$, the current is less than expected as mobility decreases at higher voltages

# Latch Up

In fabrication, we often see a [[thyristor]] being formed, 2 cross coupled [[Diode]]s with positive [[Feedback]]

This is a major design setback


# Scaling

Here, we define a factor $S$, which we are using to scale the MOSFET

- Packing density increases by $S^{2}$
- $C_{ox}$ goes up by $S$, increasing the transconductance by $S$
- Load capacitance has been reduced by $S$
- All voltages are scaled by $S$
- Drain current is scaled down by $S$
- Slew rate goes unchanged with scaling
- Total delay is given by the total voltage change divided by $S$, the delay reduced by $S$
- Static power is reduced by $S^{2}$
- Dynamic power is reduced by $S^{2}$, tho since it's actually a decrease by a factor of $S$ as the frequency is reduced by $S$
- Power delay product, which is a measure of the quality of the device

# Mobility

The mobility of the [[Charge Carriers]] is limited. 

As temperature increases, the lattice atoms vibrate a lot, which causes a reduction in mobility. The empirical relation is roughly $T^{\frac{-3}{2}}$

To avoid this, we can dope using germanium, which increases the strain in the device, which causes the lattice atoms' vibrations to matter less, allowing the charge carriers to pass without interference.

At lower temperatures, roughly around 77K, the electrostatic effects of mobility dominate




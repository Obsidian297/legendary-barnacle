# Real [[MOSFET]]

Every MOS consists of two colours
- Red is the polysilicon
- Green is the diffusion region
	- P+, N+ diffusion is here

# Multipliers and Fingers

The metal has sheet resistance. When looking at a wide transistor, the sheet resistance causes voltage drop via [[Ohm's Law]].

This means that there could be a point in the [[MOSFET]]' gate which is at 0V.

This means that there will be a point where the conduction of the MOS abruptly stops.

We can't fix this by using higher voltages, since that will cause permanent damage to the MOS.

To fix this, we will use fingers, which helps in reducing the drops in voltage, as the MOS is split from the fingers. This reduces the series resistance of the system.

To accommodate more current, we can use multipliers. 

$$\text{Effective Width} = W \times \text{(Number of Fingers)} \times (\text{Multiplier})$$

The MOS has a set voltage and current limit. To accommodate more current for the same voltage, we can effectively stack transistors using the Multiplier concept

Now, fingers don't scale linearly due to short channel effects.
# Alternate Structures

- Doughnut Transistor
- Waffle Transistor
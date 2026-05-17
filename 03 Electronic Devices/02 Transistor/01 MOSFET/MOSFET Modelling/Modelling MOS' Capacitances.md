In this page, we will be seeing how to model [[MOSFET]]'s [[Capacitance]]

When dealing with [[Digital Circuit]], we want to limit the capacitance, so we want to 

The capacitances depend on the $C_{ox}$, since that is how capacitance is defined: the change in charge per change in voltage. The charge comes about the short channel, which is formed by the $C_{ox}$

Types of capacitances:
- $C_{gb} = \frac{\epsilon_{ox}}{t_{ox}}(W\times L)$
	- This is active during CUTOFF. When the MOS is in operation, we consider it to be 0
	- This is [[MOSCAP]]
- $C_{gs}, C_{gd}$, also called channel capacitance
	- These are turned on when the channel is formed
	- Basically, take the $C_{gb}$, when the channel is formed, the capacitance is formed, and we split it into the SOURCE, DRAIN
	- $C_{gso}, C_{gd0}= \frac{\epsilon_{ox}}{t_{ox}}(W\times \text{overlap})$
	- This refers to the capacitances formed by the overlap between the GATE, SOURCE/DRAIN
	- $C_{gd}$ is smaller than $C_{gs}$ because of pinchoff
- $C_{db}, C_{sb}$
	- These are capacitances formed by the [[Junction]] 
	- These are measured per unit width
		- $C_{sb}$ only goes to zero if both are shorted

![[Pasted image 20250920103844.png]]

Also, suppose we join two modules. This will be modelled using an interconnect.

This interconnect will be modelled using an [[RC Circuit]], with the capacitance being modelled as $C_{wire}$

Do not forget to also include the [[Miller Effect]] for the interconnect. Also, when analysing the interconnect, we only care about the output capacitance of the first stage and the input capacitance of the second stage

If we double the size of an [[Inverter]], the following happens
- The capacitive load doubles
- The current doubles

Regarding the delay, we will see that the there isn't a direct benefit
$$R(C_{self-load} + C_{load})$$

While the resistance decreases, and the self load increases in such a way that there's no change, the load doesn't change.
## Capacitance at the Loads

- The drain capacitance gets shifted to the drain side
	- Regarding the output, all the MOS directly connected to the node have their drain capacitance added up
- The overall gate capacitance for each input is the sum of the PMOS, NMOS gate capacitance
- The source to [[AC]] ground capacitance will be ignored
# Relation with [[Analog Design]]

These capacitances are a function of the bias voltage. It increases, uptil it starts to saturate
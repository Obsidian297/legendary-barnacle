Current Mirror is a [[MOSFET]] circuit which aims to solve two major problems

- [[Temperature]] changes, which changes the bias point
- [[Noise]] from the supply voltage

To avoid this, we can use MOSFETs to self bias using the diode connection.

We can control the conductance using the fact that $g_{m} = \mu_{n}C_{ox}(W/L)V_{ov}$, as seen from [[Small Signal Modelling for MOSFET]], we can control 

We will want the both to be in saturation

We see the following
$$I_{ref} = \frac{\mu C_{ox}}{2}(\frac{W}{L})_{1}(V_{b}-V_{th})^{2} $$$$I_{out} = \frac{\mu C_{ox}}{2}(\frac{W}{L})_{2}(V_{b}-V_{th})^{2} $$

Now we see the beauty of the current mirror $$\frac{I_{ref}}{I_{out}} = \frac{(W/L)_{1}}{(W/L)_{2}}$$

For this to hold, we need the MOS to be perfectly matched.

![[Pasted image 20250814175553.png|600]]
## Why even have a current mirror?
#caveat 

The circuit needed to generate the reference current consumes a lot of space. If we want a specific valu, it is much easier to mirror it than to make another reference current.

# Accounting for Channel Length Modulation

Due to channel length modulation, we see that the current mirror relation changes to be $$\frac{i_{2}}{i_{1}} = \frac{(W/L)_2}{(W/L)_1}\frac{1+\lambda V_{DS1}}{1+\lambda V_{DS2}}$$

We can't assume $V_{DS1}=V_{DS2}$ as

We want $\lambda\downarrow\rightarrow r_{o}\uparrow$

# Cascode Current Mirror
![[Pasted image 20250819173359.png|500]]


# Overdrive Voltage

We want to operate the MOSFET in [[MOSCAP#Strong Inversion|strong inversion]]. This is called the overdrive voltage.

# [[Matching]]

If I want my current mirror to output double the current, we can reduce the width to half. However, this isn't recommended, as seen in [[DAC#R-2R DAC|here]]

Instead, we will use 2 matched transistors to get the appropriate $W/L$ ratio

# Cascode vs Cascade

Imagine you are in a queue, that is a cascade

Imagine if the entire queue is on top of you, that is cascode.

Cascode is helpful in increasing the output resistance
# Cascaded Gain

When I'm looking at 2 amplifiers, with gain $A_{1}, A_{2}$, and they are attached to each other, we often say that the overall gain is $A_{1}A_{2}$ 

However, this isn't tru

When we that the gain is $A$, we assume that the load is not connected.

HENCE, WE CANT BLINDLY ASSUME THE GAIN due to loading effects.

# Ways to calculate the Gain

- We can use the [[Small Signal Modelling for MOSFET]]
- We can use $A_{v}= -g_{m}R_{out}$, by calculating the output [[Impedance]]
	- Here, we will be using the effective $g_{m}$ to account for the loading effects mentioned earlier
		- However, it doesn't need to be included, there isn't much error
- THIRD WAY



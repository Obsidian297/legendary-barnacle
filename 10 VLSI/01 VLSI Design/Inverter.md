Using [[CMOS Design]], we can design [[Logic Gates]]. Using just a p and n channel [[MOSFET]], we can create a NOT gate

![[Pasted image 20250812164702.png]]

To make the current profile, we superimpose the PMOS, NMOS currents. This gives us the profile
![[Pasted image 20250812165353.png|700]]

![[Pasted image 20250819024405.png]]
# Why is NMOS connected to ground?

Let's take the opposite case, let's connect the NMOS' drain to VDD.

If the gate voltage is VDD, then 
- For the transistor to be ON, $V_{GS} > V_{th}$
- $V_{GS} = V_{G} - V_{S} \rightarrow V_{S} < VDD - V_{th}$

Our output voltage swing has been limited from $0\rightarrow VDD$ to $0\rightarrow VDD - VTh$

# Conversion to Other [[Logic Gates]]

- If we have two [[Switch]] in parallel, that is equivalent to OR gate
- If we have the switches in series, that is equivalent to AND gate

The CMOS requirement, ie, to minimise the power loss, we need to provide the complimentary function. Basically, we will take the function, and then give the compliment (switching $+,\cdot$) to the other switch.

Say we have a function $f(x1, x2...xn)$, we will give it to NMOS, and then give the compliment to the PMOS. This means that we get the inverted output.

$$\text{All CMOS logic will have a bar on top}$$

## Design Requirements

- Don't have many transistors in series, in general, we don't put more than 4 transistors in series
- Don't make the logic too complex, this actually slows down the system

However, these are very generalised points. 

Sizing is a major issue.

Think of the system as an [[RC Circuit]], the transistor acts as a resistor and we charge up a [[Capacitance]] to simulate the logic. The sizing requirements play with the fact that we want to liken the transistor to resistance

- If two transistors are in series, we need to double their width
	- We can't change the length as it is assumed that unless some delay action is required, the optimal performance is achieved at shortest length
- Follow the Series-Parallel Law
	- For NMOS 
		- For $\cdot$ ,the transistors will be in series and the width will be doubled. 
		- For $+$, the transistors will be in parallel, but the width won't change
	- For PMOS
		- For $\cdot$, the transistors will be in parallel and the width will be the same
		- For $+$, the transistors will be in series, but the width will be doubled



# Why is PMOS in the [[Resistor Network]]

- PMOS is kept in the Pull Up Network because they have higher swing when connected to $V_{DD}$; the swing is $V_{DD}$
- NMOS' swing is $V_{DD}-V_{TN}$
- Hence, we prefer PMOS

# Rise and Fall Time

## Rise Time

![[Pasted image 20250914011715.png]]

## Fall Time

![[Pasted image 20250914011627.png]]
## Linear Charging

When the current is constant, the charging is linear.

This is responsible for the first term in the expression

## More about the constant

$$\frac{k\tau}{C} = const$$

This $C$ also includes the self-[[Capacitance]]

There is an inter-dependence between previous stages, if you increase the width of one stage faster, you increase the load presented to the previous stage, making that slower.

Hence, there needs to be global optimisations to increase the speed of the circuit.

Let's have a look at all the capacitances:
- As the width increases, the **floor capacitance**, ie, the self load increases
- There is capacitance along the walls between the channel and the drain
- There is a parasitic capacitance caused by the non-zero overlap between the gate and the drain. This capacitance is subject to the [[Miller Effect]]

This means the actual expression is $$\frac{k\tau}{C_{ext} + \alpha k} = const$$
This means that our $\tau$ is dependent on width uptil a point where [[power]] increases linearly, but the time constant doesn't drop further

### Minimum Sizes

The smallest element that we can size in a transistor is the contact length. This is taken as $\lambda$

There should be clearance of at least $\lambda$ between a contact

We take the channel length to be between $\lambda, 2\lambda$

We take the load capacitance to be $2(\text{width + 2}\times\text{length}) C/length$

# [[Noise]] Margin
![[Pasted image 20250914011044.png]]

![[Pasted image 20250914011159.png]]
![[Pasted image 20250914011218.png]]

![[Pasted image 20250914011439.png]]



# Benchmarking
#application 

The best way to benchmark a [[Transistor]] is to make an inverter and drive a capacitance.

However, the question now becomes: what capacitance?

We are always driving some load.

We can drive the same technology with the [[Modelling MOS' Capacitances|caps mentioned here]]


So, what we can do is make a ring oscillator and characterise the [[Frequency Response]]

#elab 
The delay of the circuit: $f = \frac{I_{on}}{CV_{DD}} = \frac{1}{ N\tau }$ is constant for a technology

It is equivalent to the GBW in [[Analog Design]], a constant for the technology


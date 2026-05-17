The basic principle here is that the valu of the [[Bits]] are $\Sigma_{i=1}^{N} \space 2^{N-1}b_{i}$

We can use a [[Feedback#Adder|Adder]], since adding currents are much easier to add than voltages. We could also convert to charge and then add them.

We can use binary weighted resistors and add them.

The merit of the [[OpAmp]] based adder is that the switch corresponding to either 0 or 1 has no [[parasitics]], since both are at Ground.

However, there are two issues
- To have a large [[Data Signal Handling#Dynamic Range|dynamic range]], we need a large range of resistors, even for 8-Bit DAC
- If the resistors have tiny inaccuracies, the reconstruction will be flawed.

# R-2R DAC
To overcome this, we use an R-2R network

How can we make accurate resistances, more specifically, we have something that works for R, how can we make an accurate 2R?

- We can halve the width
	- Not recommended, as the width is fixed throughout to avoid edge effects
- We can double the length
	- Not obvious why it's not good. It's because it isn't obvious where the resistance comes from: look at the contacts
- The best way is to put 2 resistances in series

# Voltage Division by Binary Weighted Capacitors

#comeback 

# D2A Conversion Using Resistor Strings
![[Pasted image 20250926021457.png]]
Resistor strings DAC generate $2^{N}$ voltage levels using strings of identical resistors. The desired output is selected using [[Decoder]].

This is akin to [[Tree]]

Deeper the tree, the greater the [[RC Circuit]] time constant.

The time taken to charge the input of the buffer is $$\Sigma_{n=1}^{N}\space nRC = \frac{N(N+1)RC}{2}$$

This means that for large depths, the time takes quadratically more time.

## Digitising

We can use [[Decoder]] to eliminate some of the delay. However, since we have parallel lines, the stray capacitances add up.

Hence, the switches need to be large enough to charge up the capacitances.

# Row-Column Decoding

We can use this as in the case of memories.

- We split the sample into MSB/LSB, taking one as the rows, other as the column
- We use [[Decoder]]
- As the decoder work has been split into, we see much faster conversion
- 3 additional gates will be turned on, this causes a lot of [[Power]] loss. To minimise this, we turn on $V_{Ref}$ is on 
# Concatenation

DACs quickly become very complex as the [[Instrumentation#Resolution|Resolution]] increases

To avoid this, we can concatenate two DACs, by splitting the input into 2 parts.

We'll just need to scale one so that the addition gives us the proper output

We can also use different architectures. This is great for [[Matching]] purposes. 

- We can use the resistor string's lowest non-ground voltage to be the $v_{Ref}$ for the next DAC
	- Here, we will use the bits to home in on the 2 voltage levels between which the output lies
- Interpolation: 
	- Here, we use 2 resistor strings and 2 decoders. The decoder looks at the first set of bits, and that is treated as a coarse step. 
	- All even bits are shorted, all odd bits are shorted
	- Now, the decoder will select the decoded bit, and a bit above that. 
	- This gets passed to the next DAC, which allows us to have a fine division
		- The division need not be equal between the two stages, we can adjust the stages so that the less bit one goes to the one that has more delay
		- Remember to either
			- Switch the odd and even so that the proper bits get added
			- Use two's compliment if the smaller voltage is selected
	- Now the second stage will act as the FINE tune

# Current Scaling

One easy implementation of Current scaling DAC is by using a similar set-up seen in [[Feedback#Adder|adder]], where the low bit DAC is fed with a resistor of value $(2^{N}-1)R$

## Concatenating Charge Redistribution DACs

Recall that a capacitive charge redistribution DAC has an extra minimum value $C$ such that the total capacitance is $2^{N}C$

Instead of scaling the capacitances, we can scale the voltages.

However, the issu is that capacitor cannot be treated as a voltage source.

We can't use a buffer due to the offset voltage present.

To fix this issu of capacitive-capacitive concatenation, we can use a coupling capacitor instead of the extra minimum valu capacitor

This coupling capacitor should have the same capacitance as the extra capacitor. If the total capacitance of DAC-2 is $2^{M}C$, we get

$$C = \frac{C_{C}2^{M}C}{C_{C}+2^{M}C}$$

# Charge distribution using equal Capacitance

Here, we are just using 2 grounded capacitors.

Conversion is done serially, starting with **LSB first**

- First, pre-charging is done.
	- Make sure that $C_{2}$ is discharged 
- Each subsequent charging causing division by 2
- Ensure $C_{2}$ is never discharged
- You can get as much resolution as possible, given the charge sharing the [[Switch]]es have
- In real life, we don't rely on a single capacitor, we do averaging of a large number of capacitors, this allows us to minimise the [[Matching]] error


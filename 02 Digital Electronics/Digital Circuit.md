This forms the basic of [[Computer Architecture]], using [[Logic Gates]]

Via [[Boolean Algebra]] , we can form a logical expression.

We can also design such Logic Circuit that have a master signal, ie, a clock. Such systems are called synchronous systems

Digital systems are of two types:

1) Combinatorial
	- These systems have no memory, ie, they cannot hold onto a state. 
2) Sequential Circuits
	-  These use combinatorial circuits. These circuits also use [[Feedback]]. Most importantly, these circuits make it possible to realise [[Memory]]

# Difference between Discrete and Digital

Digital systems have quantized values, ie, they are only allowed to take specific values.

Discrete systems have values at specific times.

# Digital System Design

Refer to [[Karnaugh Maps]]

# Physical Implementation

Using a positive logic system, we assume $\underbrace{V_{SS} = 0}_{low}$ and $\underbrace{V_{DD} = 5}_{high}$

![[Pasted image 20241211012034.png]]

We use [[CMOS Design]], which is realised using [[MOSFET]]

This explains their behaviour

![[Pasted image 20241120023251.png]]

Basically, when the Gate voltage is the same as the fixed voltage, the switch acts as OFF

## Propagation Delay

It is the length of delay that it takes a logic gate to reach stable state

This occurs due to the [[Capacitance]] present in the [[Logic Gates]]

$$t_{p}= \frac{CV_{DD}}{2I_{D}}$$
## [[Power]] Dissipated

$$P_{D}= fCV_{DD}$$
## Fan-IN

Fan-IN refers to the amount of inputs of a logic gate.

Physical logic gates with a large fan-in tend to be slower than those with a small fan-in. This is because the complexity of the input circuitry increases the input capacitance of the device


## Fan-OUT

Fan-OUT refers to the number of outputs of a logic gate


## FO4

# Scaling the Circuit

![[Pasted image 20260424070755.png]]


 


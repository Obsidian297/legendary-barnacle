

The complexity of the gate is covered by the logical effort.

![[Pasted image 20250908121713.png]]

Here is an outline of the terms:
- $g$ is the logical effort and is defined as the ratio of the input capacitance of the driving gate to the input capacitance of an inverter that can drive the same current
	- Basically, make the [[MOSFET]] representation, find the [[Modelling MOS' Capacitances|parasitics]] and then the ratio
- $p$ is the ratio of the output capacitance of the gate to the output diffusion cap of an [[Inverter]] with the same current capabilities
- $h$ is the electrical effort, ie, $\frac{Cout}{Cin}$

So this is our approach calculating the delay:

- Size the gates and get the input, output capacitances from [[Parasitics|Here]]
	- Input Capacitance comes out to be Cdg + Cgs
	- Output capacitance comes out to be Cdg + Cds
- Find load capacitance
- Compare with the inverter and get our parameter values
- Insert in formula $d=p+gh$

Now, let's look at a deeper look

# Path Analysis


G, path logical effort is defined as the product of the logical effort from the input all the way to the load [[Capacitance]]

H, path electrical effort, is defined as the product of the electrical effort from the input all the way to the load cap

We cannot say that total effort is equal to $GH$, since this doesn't take the branches into account. While the branches don't matter in terms of the delay, they do make the pre-branch [[Logic Gates]] take longer to charge

Now, we introduce a new factor, the branching effort, $b = \frac{C_{path} + C_{off-path}}{C_{path}}$

Now, $F=BGH$

Now, say that there are N stages, we can say that for each gate, $f = F^{1/N}$

# Optimal Tapering

Using this, we can figure out the number of stages needed to drive the load

$N_{{opt}} = \log_{\hat{f}}F$

Now, when we are adding additional inverters is an interesting discussion. Typically, we put it in front the heaviest loaded [[Logic Gates]]

# Branching


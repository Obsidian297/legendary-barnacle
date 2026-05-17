Here, we will cover complex [[Adder]] designs

The crux of the implementation is that $A,B, C_{in}$ are symmetrical and can be exchanged

Adders' [[Big O]] is quite linear, however, even something like Ripple Carry can be preferred. This point comes around 3-4 [[Bits]]

As carry is on the critical path, $C_{out}$ needs to be generated as fast as possible

This can be re-written as 
$$C_{out} = \bar{A}\cdot \bar{C_{in}} + \bar{B}\cdot \bar{C_{in}} + \bar{A}\cdot \bar{B}$$
$$\text{SUM} = \bar{C_{out}}\cdot(A+B+C_{in}) + A\cdot B\cdot C_{in}$$



![[Pasted image 20260220044045.png]]

We see that for the SUM, CARRY functions, they have symmetrical [[Boolean Algebra]], which means that we can reduce the series load (refer to [[Elmore Delay]]) that typically comes from [[CMOS Design]]. This leads to the Mirror Adder Design

![[Pasted image 20260424020304.png]]

To reduce the delay more, we can alternate between have an [[Inverter]] and not having a delay in the mirror adders.

However, now we will need inverters. However, this is fine since the delays would be on the non-critical paths.


# CLA

We notice how there are 3 cases regarding the existence of $C_{out}$

- If A,B are both 0, $C_{out}$ is always 0 => K
- If A,B are both 1, $C_{out}$ is always 1 => G
- If A,B are different, $C_{out} = C_{in}$ => P

Now, we see how these three cases are mutually exclusive. 

P requires an XOR gate, which would add to the delay. However, there are 2 ways to approach this
- We can use an OR gate and override the case when $G=P$ so that only $G$ is valid then
- We can use [[Dual Rail Logic]]

We can use [[Recursion]] and find all the carries, however, the time spent on this compensates for the time saved by finding the carries early.

We arrive at $$C_{i+1} = G_{i} + P_{i}C_{i}$$



## Manchester Carry Chain

This is a [[Dynamic Logic]] implementation of the carry chain discussed earlier.

![[Pasted image 20260128145238.png]]

The worst case delay comes when $P=1$ for all bits, which leads to a delay proportional to $n^2$

To overcome this delay, we can add a bypass switch when all the $P$ in a set of bits is equal to 1

#caveat The reason this doesn't have the pitfall that [[Dynamic Logic]] has is because the two select inputs, P and G, are always stable. The precharged output of the cap will never be wrong

#caveat If we are making $P$ using OR instead of XOR, we will make $G$ gate much stronger, making it have a stronger pull down.
## Carry Select Adder

Here, assuming we don't have an area constraint, we will duplicate the hardware and have one adder solve the case when $C_{in} = 0$ and another where $C_{in} = 1$

Looking at linear stacking, typically, we split the input array into groups of 4.

We don't need the [[MUX]] design for the first stage since we know the initial carry.

Instead of using groups of 4, we can use groups of different bits. This is called square root stacking.

Now, the time complexity becomes proportional to the square root of the number of bits. This works for wider groups of addition

So for 32 bit addition, we will have the outputs arrive at 


![[Pasted image 20260211143209.png]]

Imp points:
1) One cycle is needed to generate GPK
2) The carry alternatives (this refers to the outputs of the adder with different Cin) take m cycles
	1) Hence, the carry alternatives take (m+1) cycles to fully come out
3) With the first stage, the initial carry is known, hence, the sum is ready in (m) cycles for (m) bit initial stage, and hence, the Cout is ready at (m+1)



We can make it more optimal. We don't need every stage to be ripple carry, we can use more optimal sizing.


# Tree Adder

These are also called log adders

Here, we will obtain multi bit values for $G,P$

Once the highest order P,G have been generated, the final carry can be computed in one step from the input carry

This may make you think that the intermediate carries aren't important. However, the individual sum bits depend on the intermediate carries.

$$G_{u:l} = G_{u} + P_{u}G_{l}$$
$$P_{u:l}=P_{u}\cdot P_{l}$$
**Here, the critical path is the bitwise sums**

## Brett Kung Adder

- G,P are successively computed over groups that progressively double, making this a [[Big O|logarithmic algorithm]]
- Values of multiple orders of $G,P$ will be used to calculate successive bits
- The same hardware can be used to generate the $G$ as well as the carries
- We will assume a unit time approximation, which means that the basic logic functions take the same amount of time
	- Let's look at a timed approach
		- $t=0$: all input bits and $c_0$ are available
		- $t=1:$ all $P_{i}^{0},G_{i}^0$ are available, remember that $c_{1} = G_{0}^0$
		- $t=2:$ all 2 bit $P,G$ are available
		- $t=3:$ all 4 bit $P,G$ are available, $c_{4}=G_{3:0}^2$ 
		- $t=4:$ all 8 bit $P,G$ are available

![[Pasted image 20260211143044.png]]
![[Pasted image 20260211143129.png]]

# Serial Adder

![[Pasted image 20260220033325.png]]

This architecture is used when we want low [[Power]] consumption and speed isn't a bottleneck

This adder has no bit limit
# Carry Save Adder

This is a special adder where the output is 2 words that must be added to produce the result.

Essentially, we are stacking 2 full adders.

We are able to sum without needing to ripple.

![[Pasted image 20260220022521.png]]

After tiling the carry-save adders, we will need to store the output in 2 [[Register]]s, one for the carry and the save, which will be added later - a [[Counter]] could be used, since we just need to check how many 1s there are.



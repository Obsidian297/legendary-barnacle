This deals with [[Analog Design]]

When we are dealing with [[CMOS Analog IC Design]], we notice that there is a delay (or a certain rate of change) when dealing with changing inputs.

This delay mainly comes due to [[Modelling MOS' Capacitances]]

For low frequencies, we can largely ignore the effects of these [[Capacitance]], since their impedance would be close to infinity 



Now, if we look at the [[Frequency Response]], we get $$A(\omega) = \frac{A_{o}(1-j\omega \frac{C_{gd}}{g_{m}})}{1+j\omega(C_{gd} + C_{o})r_{o}}$$

This leads to the concept of the cut-off frequency of a given [[MOSFET]] 

Following are the ranges when we can ignore each of the terms

- The numerator can be ignored till around $10^{12}Hz$
- The denominator can be ignored till around $10^8Hz$ if there is no capacitive load (ie, $C_{o} = 0$ )


However, we should not assume constant until $10^{8}Hz$, since the additional stages that we add, there will be additional load.

## General Way to find the transfer function

1. Draw the circuit
2. Draw all the device capacitances
3. Remove or mere capacitance
4. Do one of the following
	1. Compute the transfer function and plot the [[Bode Plot]]
	2. Find the poles by inspection


# [[Control System]]

Here, we will take a look at the transfer function, specifically, the [[Singularity|Pole]], looking at a close look at the [[Bode Plot]]

One way we could handle the pole is using [[Stability#Pole Zero Cancellation|Pole Zero Cancellation]]

# Handling $C_{GD}$

Using the [[Miller Effect]], we can make our [[Small Signal Modelling for MOSFET]] much easier as now, we can use our regular modelling techniques.

Otherwise, we would've needed to use KCL, KVL as $C_{GD}$ would connect the GATE, DRAIN

However, there are 2 issues:
- Miller's Approximation has introduced a new pole
- Miller's Approximation has eliminated a zero

The reason we call it an approximation is because the gain is not constant at all frequencies, $-g_{m}r_{d}$ is a good approximation, but not the whole story
# Gain Bandwidth Product

The gain of a MOS is given by $-g_{m}r_{o}$

The bandwidth is given by $\frac{1}{r_{o}(C_{db}+C_{dg})}$

Taking the product, we get 

$$G\times BW = \frac{-g_{m}}{C_{db}+C_{dg}} = \frac{\mu_{n}V_{ov}}{\eta L^{2}}\approx (50-60GHz)_{max}$$

This tells us that there is a tradeoff between gain and bandwidth

For a single [[Singularity|Pole]] system, the gain crossover frequency gives us the Gain-Bandwidth Product, ie , $$G\times BW = A_{d}\times \omega_{-3dB}$$

## [[Analog Design]] in action

- Say I double the current
- This means that I doubled the gain
- If I analyse the circuit, I see that my bandwidth remains the same
- This means that I have doubled my gain-bandwidth product
- However, this isn't something I can do for free, since by doubling the current, I have doubled [[Power]] consumption

## Analysing the Cascode Amplifier


We see that the [[Control System#Transfer Function|transfer function]] is very complex. We can simplify the denominator to the form $$(s+\frac{s}{w_{p_{1}}})(s+\frac{s}{w_{p_{1}}})$$
We can see similarity to the [[RC Circuit]], ie, the [[Singularity|poles]] would be of a similar format

The poles come out to be $$\omega_{p_{1}} = \frac{1}{R_{out}C_{O}} , \omega_{p_{2}} = \frac{1}{R_{M}C_{M}}$$
Where
- $R_{out} = \frac{g_{m_{2}}}{g_{ds_{1}} g_{ds_{2}}}$
- $R_{M} = \frac{1}{g_{m_{1}}+g_{ds_{1}}+g_{ds_{2}}}$
- $C_{O} = C_{gd2} + C_{db2} + C_{L}$
	- $C_{db_{1}}$ can be taken as the load capacitance
- $C_{M} = C_{db1} + C_{gs2} + C_{gd1}$

$\omega_{p_{1}}\approx\frac{1}{g_{m2}r_{o_{1}} r_{o_{2}}C_{o}}$ is dominant, and it is dominated by the cascode node

We an making the following table


|               | CS Amplifier            | CS Amplifier with Cascode      |
| ------------- | ----------------------- | ------------------------------ |
| **Gain**      | $-g_{m}r_{o}$           | $-g_{m1}g_{m2}r_{o1}r_{o2}$    |
| **Bandwidth** | $\frac{1}{r_{o}c_{o} }$ | $\frac{1}{g_{m2}r_{o2}C_{o} }$ |



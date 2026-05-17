#Sources https://techweb.rohm.com/product/power-device/si/18332

This is an [[RC Circuit]] which has [[Induction]] as well

There are two effective storage units, so the [[Differential Equations#Order|order]] is two.

Given our understanding from [[Laplace Transform]], for the circuit to be stable, it needs to have both the poles in the LHS

The understanding will be similar to [[Frequency Response]], with the different types of damping

Regarding the speed of the [[Response]], we have

Crit damp > Under damp > Over damped

In crit and over damped, we see no oscillations, however, crit damp is very hard to design

When deriving their equations, keep the following in mind

- Use current when RLC are in series
- Use voltage when RLC are in parallel
# Q Factor

The ” Quality Factor (Q factor)” is a crucial metric that quantifies the sharpness and selectivity of a signal at the resonance frequency. A high Q factor indicates a sharp signal characteristic, while a low Q factor suggests a broader characteristic. This value reflects the circuit’s ability to efficiently store energy and minimize losses, significantly impacting the precision of electronic filters, oscillators, and antenna designs.

![[Pasted image 20250804021739.png]]

# Series

Resonance is when the current in the RLC is maximum, ie, the [[AC#Reactance|Impedance]] is minimum.

Impedance is minimum when $\omega = \frac{1}{\sqrt{LC}}$
## Bandwidth
[[OpAmp with Capacitors#Why $3dB$?|3dB]] frequency is when the current is $\frac{1}{\sqrt{2}}$ of max, this leads to two values, $\omega_{L}, \omega_{H}$ 

![[Pasted image 20250803232208.png]]

The bandwidth comes $\frac{R}{L}$ for series

$$Q = \frac{\omega_{o}L}{R}$$

# Parallel 

At resonance, impedance is maximum, and voltage is maximum

$$Q = \omega_{o} CR$$
# As a [[Filter]]

Using this as a filter, I run into an interesting problem, if I minimise the ripple, ie, increasing the accuracy, the speed of the circuit decreases

# [[Stability]]

![[Pasted image 20260218172408.png]]

Including the inductor's resistance and the ESR of the [[Capacitance]], we get the above transfer function

However, while we can boost the [[Bode Plot#Phase Margin|Phase Margin]] by adjusting the cap branch's zero, we have the following losses:
- There can be voltage ripple
- There will be [[Power]] loss across the ESR
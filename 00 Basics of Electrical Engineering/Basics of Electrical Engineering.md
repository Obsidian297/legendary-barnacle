# Current
$i = \frac{dq}{dt}$ 
It is defined as the flow of electrons in a closed loop.

However, its convention states that it is the flow of positive charge carriers. Thus, a negative current just means that it flows in the opposite direction.

**Current only flows in a closed loop.** 

#elab 
Current direction is positive to negative for loads.
Sources have the direction reversed
# Voltage
It is defined as the difference in energy levels between two points of a circuit per unit charge

# [[Power]]

$P = VI$ 

More generally,

$\Delta W = \int_{t_{1}}^{t_{2}}P\space dt = \int_{t_1}^{t_2}vi\space dt$  

## Tellegen's Theorem

Power is conserved in a closed electrical circuit

**Power supplied = Power absorbed**

This is just an extension of the conservation of energy

# [[Ohm's Law]]

$V = IR$
# Waveform
There are 3 main types of waveform:

- DC
- AC
- Randomly Changing

Randomly changing waveforms need not be [[Noise]]

# Resonance

This is a specific frequency of a system where the power output is maximum and the [[Phase#Phase|Phase]] is minimum

# Bandwidth
It is defined as the optimal range for a given system to function

## Bandlimit

It refers to the limit of the signal's energy, ie, outside the bandlimit, the signal has 0 energy of those frequencies

# Average Voltage
![[Pasted image 20240331115230.png]]

Average value of current refers to the DC current when applied gives the same amount of charge as the AC current over a half cycle

Generally, we use the average voltage to be $\frac{2V_{o}}{\pi}$ 

The general form is $$V_{avg} = \frac{1}{2\pi}\int_{\alpha}^{\pi}V_{m}sin\theta \space d\theta$$

# RMS 
![[Pasted image 20240331115329.png]]

RMS value of an AC current refers to the DC value of current that generates the same power as the AC current for the time period.

Generally, we take this valu to be $\frac{V_{o}}{\sqrt{2}}$ 

For a general waveform, we take $$V_{rms} = \sqrt{\frac{1}{2\pi}\int_{\alpha}^{\pi} (V_{m}sin(\theta))^{2}d\theta}$$

#caveat 
For [[Power]], we don't use RMS, because it doesn't give us any physically meaningful. $I^4$ means nothing physically

# Power Factor


![[Pasted image 20241004225927.png]]

$S = P +Q$

Remember, these are [[Complex Number]]

If it mentioned that it is **lagging**, it means that **current is lagging**

If the current is lagging, that means that [[Induction]] dominates the [[Capacitance]] of the circuit.
